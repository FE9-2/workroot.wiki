## 모달 시스템 구조
### **모달 상태 관리**: `useModalStore` (Zustand)
```typescript
// store/modalStore.ts
interface ModalStore {
  modalType: string | null;
  modalProps: any;
  openModal: (type: string, props: any) => void;
  closeModal: () => void;
}
```

### 
2. **모달 타입**
```typescript
// types/modal.d.ts
export interface VerifyApplicationModalProps {
  isOpen: boolean;
  formId: string | number;
  className?: string;
  onVerify: (data: { password: string; phoneNumber: string; name: string }) => void;
  onClose?: () => void;  // optional로 정의됨
}
```
### 
3. **모달 사용 방법**
```typescript
// 모달 열기
const { openModal } = useModalStore();
openModal("verifyMyApplication", {
  formId,
  isOpen: true,
  onVerify: handleVerifySuccess
});

// 모달 닫기
const { closeModal } = useModalStore();
closeModal();
```

4. **Optional Chaining 사용 이유**
- `onClose`가 optional prop으로 정의되어 있어서

- 모달이 여러 상황에서 재사용될 때 `onClose`가 항상 필요하지 않을 수 있음

- 타입 안전성을 보장하면서 에러 방지
```typescript
onClose?.(); // onClose가 undefined여도 에러가 발생하지 않음
```

## 모달 흐름
1. FormActions에서 모달 열기 요청
2. useModalStore가 모달 상태 업데이트
3. ModalProvider가 해당 타입의 모달 렌더링
4. 모달 내부에서 작업 완료 후 closeModal 호출
5. useModalStore가 모달 상태 초기화

이렇게 중앙 집중식으로 모달을 관리하면서, 각 모달 컴포넌트는 독립적으로 재사용 가능한 구조로 설계되어 있습니다.