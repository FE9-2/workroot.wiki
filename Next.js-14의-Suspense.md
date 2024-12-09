### **Next.js 14의 `Suspense`**

`Suspense`는 React의 기능으로 비동기 데이터를 렌더링할 때 로딩 상태를 선언적으로 처리할 수 있게 해줍니다. Next.js 14에서 `Suspense`는 **React Server Components (RSC)**와 잘 통합되어 클라이언트와 서버 모두에서 데이터를 효율적으로 로드할 수 있게 해줍니다.

---

### **1. 주요 특징**
1. **비동기 데이터 처리**:
   - 데이터가 로드되는 동안 "로딩 상태"를 표시합니다.
2. **React Server Components 통합**:
   - Next.js 14에서 서버 구성 요소(Server Components)와 클라이언트 구성 요소(Client Components) 모두에 사용할 수 있습니다.
3. **코드 스플리팅**:
   - React의 코드 스플리팅을 통해 필요한 부분만 로드, UI 성능을 개선합니다.
4. **스트리밍 지원**:
   - `Suspense`와 함께 `next/navigation`의 `useRouter`를 사용하면 React의 스트리밍 기능을 활용할 수 있습니다.

---

### **2. 기본 사용법**

#### **예제 1: Suspense 사용**
```tsx
// components/UserProfile.tsx
import React from "react";

async function fetchUserData() {
  // Mock API call
  return new Promise((resolve) => {
    setTimeout(() => resolve({ name: "John Doe", age: 30 }), 2000);
  });
}

export default async function UserProfile() {
  const user = await fetchUserData();
  return (
    <div>
      <h1>User Profile</h1>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
    </div>
  );
}
```

#### **Parent Component with Suspense**
```tsx
// app/page.tsx
import React, { Suspense } from "react";
import UserProfile from "./components/UserProfile";

export default function Page() {
  return (
    <div>
      <h1>Welcome to the App</h1>
      <Suspense fallback={<p>Loading user profile...</p>}>
        {/* Suspense wraps the async component */}
        <UserProfile />
      </Suspense>
    </div>
  );
}
```

#### **동작 설명**:
1. `UserProfile`은 데이터를 비동기로 가져옵니다.
2. 데이터가 로드되는 동안, `Suspense`의 `fallback`으로 `Loading user profile...`이 렌더링됩니다.
3. 데이터가 준비되면 `UserProfile`이 렌더링됩니다.

---

### **3. Server-Side Suspense**

Next.js 14에서는 `Suspense`가 서버에서 데이터를 준비할 때도 사용할 수 있습니다.

#### **예제 2: Server Components에서 Suspense**
```tsx
// app/page.tsx
import { Suspense } from "react";

async function fetchPosts() {
  // Mock API call
  return new Promise((resolve) => {
    setTimeout(() => resolve(["Post 1", "Post 2", "Post 3"]), 2000);
  });
}

function Posts() {
  const posts = await fetchPosts();
  return (
    <ul>
      {posts.map((post, index) => (
        <li key={index}>{post}</li>
      ))}
    </ul>
  );
}

export default function Page() {
  return (
    <div>
      <h1>Blog</h1>
      <Suspense fallback={<p>Loading posts...</p>}>
        <Posts />
      </Suspense>
    </div>
  );
}
```

#### **Server Components의 Suspense 처리 과정**:
1. 서버에서 `fetchPosts()`로 데이터를 비동기로 가져옵니다.
2. 데이터가 준비되기 전에 `fallback` 콘텐츠를 스트리밍합니다.
3. 데이터가 준비되면 서버에서 `Posts` 컴포넌트를 완전히 렌더링한 후 클라이언트로 전송합니다.

---

### **4. 클라이언트 구성 요소와 Suspense**

Next.js 14에서 `Suspense`는 클라이언트 구성 요소에서도 동작합니다.

#### **예제 3: 클라이언트 구성 요소에서 Suspense**
```tsx
// components/Comments.tsx
"use client";

import { useState, useEffect } from "react";

function fetchComments() {
  return new Promise((resolve) => {
    setTimeout(() => resolve(["Comment 1", "Comment 2", "Comment 3"]), 2000);
  });
}

export default function Comments() {
  const [comments, setComments] = useState<string[] | null>(null);

  useEffect(() => {
    fetchComments().then(setComments);
  }, []);

  if (!comments) {
    return <p>Loading comments...</p>;
  }

  return (
    <ul>
      {comments.map((comment, index) => (
        <li key={index}>{comment}</li>
      ))}
    </ul>
  );
}
```

#### **Parent Component**
```tsx
// app/page.tsx
import React, { Suspense } from "react";
import Comments from "./components/Comments";

export default function Page() {
  return (
    <div>
      <h1>Article</h1>
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments />
      </Suspense>
    </div>
  );
}
```

#### **설명**:
- 클라이언트 구성 요소는 데이터 로드 상태를 `Suspense`와 함께 처리합니다.
- 데이터가 준비되기 전까지 `fallback`이 표시됩니다.

---

### **5. 주요 고려사항**
1. **SSR과 Streaming**:
   - `Suspense`는 서버에서 데이터를 준비하며 초기 로딩 속도를 개선합니다.
2. **에러 처리**:
   - `Suspense`는 `ErrorBoundary`와 함께 사용할 수 있습니다.
   ```tsx
   <ErrorBoundary fallback={<p>Error occurred</p>}>
     <Suspense fallback={<p>Loading...</p>}>
       <MyComponent />
     </Suspense>
   </ErrorBoundary>
   ```
3. **클라이언트와 서버 혼합**:
   - 클라이언트 구성 요소와 서버 구성 요소를 혼합해서 사용할 때, `Suspense`가 데이터 로딩과 렌더링 최적화를 처리합니다.

---

### **6. 요약**
- Next.js 14의 `Suspense`는 서버와 클라이언트 모두에서 비동기 데이터 렌더링을 효율적으로 처리합니다.
- `fallback`으로 로딩 상태를 선언적으로 관리하며, 스트리밍과 서버 데이터 처리에 최적화되어 있습니다.
- React Server Components와 자연스럽게 통합되어 성능과 개발자 경험을 모두 향상시킵니다.