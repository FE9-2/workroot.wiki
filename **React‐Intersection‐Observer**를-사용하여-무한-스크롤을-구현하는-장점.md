### 1. 성능 효율성: 스크롤 이벤트와 Intersection Observer의 차이
기존 방식에서는 **스크롤 이벤트를 직접 모니터링**하여 특정 위치에 도달했을 때 데이터를 추가로 불러오는 방식을 사용했습니다. 그러나 이 방식은 사용자가 페이지를 스크롤할 때마다 매우 빈번하게 이벤트가 발생합니다. 이때마다 이벤트 핸들러가 실행되면 메인 스레드에 부하가 걸려, 특히 저사양 기기에서는 페이지의 반응 속도가 느려질 수 있습니다.

**Intersection Observer API**는 특정 요소가 화면에 보이기 시작하거나 사라질 때 **비동기적으로 감지**합니다. 이 API는 브라우저의 내부 최적화 기능을 사용하여 관찰 중인 요소와 뷰포트 간의 교차를 감지하므로, 이벤트 호출의 빈도를 줄이고 불필요한 연산을 줄여 성능이 훨씬 향상됩니다.

**스크롤 이벤트 기반 방식의 코드 예시**:

```tsx
function InfiniteScroll() {
  useEffect(() => {
    const handleScroll = () => {
      if (window.innerHeight + document.documentElement.scrollTop !== document.documentElement.offsetHeight) return;

      // 데이터를 불러오는 작업 수행
      console.log("Fetch more data");
    };

    window.addEventListener("scroll", handleScroll);

    return () => {
      window.removeEventListener("scroll", handleScroll);
    };
  }, []);

  return <div>스크롤하여 더 많은 데이터를 불러오세요</div>;
}
```

위 코드에서는 스크롤할 때마다 이벤트가 발생하여 **매우 빈번하게 연산**이 일어납니다. 페이지가 길어지고 데이터가 많아지면 성능이 저하될 수 있습니다.

**React-Intersection-Observer 사용 예시**:

React-Intersection-Observer를 사용하면 불필요한 이벤트 호출을 줄이고, 요소가 화면에 등장할 때만 데이터를 불러올 수 있어 성능을 개선할 수 있습니다.

```tsx
import React from "react";
import { useInView } from "react-intersection-observer";

function InfiniteScrollList() {
  const { ref, inView } = useInView({
    threshold: 0.5, // 요소가 50% 보일 때 트리거됨
  });

  // 데이터를 불러오는 함수
  const fetchData = () => {
    console.log("Fetching more data...");
  };

  React.useEffect(() => {
    if (inView) {
      fetchData();
    }
  }, [inView]);

  return (
    <div>
      {/* 기존의 데이터 목록 */}
      <div>현재 아이템들...</div>
      {/* 로딩 중이거나 다음 데이터를 불러올 때 참조할 요소 */}
      <div ref={ref}>더 많은 데이터를 불러오는 중...</div>
    </div>
  );
}
```

위 코드를 보면 요소가 화면에 등장할 때만 (`inView`가 `true`가 될 때) 데이터를 불러옵니다. 이를 통해 불필요한 스크롤 이벤트 연산을 피하고 효율적인 데이터 로딩이 가능합니다.

### 2. 간결하고 유지보수하기 쉬운 코드
React-Intersection-Observer는 관찰하고자 하는 요소에 단순히 `ref`를 연결하고, 해당 요소가 뷰포트에 들어올 때 실행할 로직을 정의하기만 하면 됩니다. 기존의 스크롤 이벤트 방식에서는 스크롤 위치 계산, 이벤트 등록 및 해제 등을 직접 관리해야 했지만, Intersection Observer를 사용하면 이러한 관리 부담을 줄일 수 있습니다.

위의 React-Intersection-Observer 코드에서 보듯, `useInView`를 이용하면 관찰할 요소의 참조를 쉽게 설정할 수 있고, 이를 통해 데이터를 로드하는 조건을 직관적으로 관리할 수 있습니다.

### 3. 불필요한 API 호출 방지
스크롤 이벤트 방식에서는 스크롤 위치를 계산하며 조건을 만족할 때마다 데이터를 불러오는 방식이 흔했습니다. 이러한 방식은 특히 사용자가 빠르게 스크롤할 때나 특정 조건에 근접했을 때 **불필요한 API 호출이 발생**할 수 있습니다.

Intersection Observer는 요소가 **정확히 화면에 나타날 때만** 데이터 로드를 트리거하기 때문에, 불필요한 데이터 요청을 방지하여 **네트워크 자원을 효율적으로 사용**할 수 있습니다. 이를 통해 서버와 클라이언트 간의 데이터 전송을 최소화하고, 결과적으로 사용자 경험을 개선합니다.

### 4. 비동기 작업과 더 나은 호환성
Intersection Observer는 **비동기로 동작**하므로 메인 스레드의 부하를 덜어주고, 페이지에서 다른 작업들이 자연스럽게 실행될 수 있도록 합니다. 스크롤 이벤트는 동기적으로 실행되기 때문에 브라우저의 메인 스레드가 차단되는 경우가 많습니다. 특히 복잡한 애니메이션이나 기타 연산이 필요한 경우, 스크롤 이벤트는 페이지의 성능을 저하시킬 수 있습니다.

반면, React-Intersection-Observer를 사용하면 비동기적으로 동작하면서 요소가 화면에 진입할 때만 필요한 데이터를 로드하도록 하여 **UI가 끊기거나 버벅이는 현상**을 줄일 수 있습니다.

### 5. 가시성 제어의 유연성
Intersection Observer는 요소가 화면에 **얼마나 보이는지에 대한 비율(threshold)**을 설정할 수 있습니다. 예를 들어 요소가 50% 이상 보일 때만 데이터를 불러오도록 설정할 수 있습니다. 이러한 기능을 통해 특정 상황에서 데이터를 불러오는 조건을 더 유연하게 제어할 수 있습니다.

```tsx
const { ref, inView } = useInView({
  threshold: 0.5, // 요소가 50% 이상 보일 때 트리거됨
});
```

위와 같은 설정을 통해 스크롤 이벤트를 사용했을 때의 모호한 조건 설정 문제를 해결할 수 있으며, 보다 **정확하게 사용자에게 데이터를 로드할 타이밍을 제공**할 수 있습니다.

### 결론
React-Intersection-Observer를 사용하여 무한 스크롤을 구현하면:

- **성능 효율성**: 스크롤 이벤트를 감지하는 방식보다 효율적이며 브라우저의 최적화된 기능을 활용.
- **코드 간결성 및 유지보수 용이**: 코드가 직관적이며 명확하게 작성되어 유지보수가 쉽고 가독성이 좋음.
- **불필요한 API 호출 방지**: 정확히 요소가 화면에 나타날 때만 데이터를 로드하여 서버의 부담을 줄임.
- **비동기 작업**: 비동기적으로 실행되어 다른 UI 작업에 영향을 주지 않음.
- **유연한 가시성 제어**: 원하는 조건으로 화면에 보이는 비율을 제어할 수 있음.

이러한 장점들 덕분에 React-Intersection-Observer는 무한 스크롤 구현 시 기존 방식보다 더 강력하고 효율적인 도구로 평가받고 있습니다.