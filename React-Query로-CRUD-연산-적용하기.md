## 데이터 조회 (Read)

useQuery 훅을 사용하여 데이터를 조회합니다:

```typescript
const { data, isLoading, error } = useQuery('posts', fetchPosts);
```

여기서 'posts'는 쿼리 키이고, fetchPosts는 데이터를 가져오는 비동기 함수입니다[1][2].

## 데이터 생성 (Create)

useMutation 훅을 사용하여 새 데이터를 생성합니다:

```typescript
const addPostMutation = useMutation(addPost, {
  onSuccess: () => {
    queryClient.invalidateQueries('posts');
  },
});

// 사용 예
addPostMutation.mutate(newPost);
```

addPost는 새 데이터를 생성하는 비동기 함수입니다[1][2].

## 데이터 수정 (Update)

useMutation 훅을 사용하여 기존 데이터를 수정합니다:

```typescript
const updatePostMutation = useMutation(updatePost, {
  onSuccess: () => {
    queryClient.invalidateQueries('posts');
  },
});

// 사용 예
updatePostMutation.mutate(updatedPost);
```

updatePost는 데이터를 수정하는 비동기 함수입니다[1].

## 데이터 삭제 (Delete)

useMutation 훅을 사용하여 데이터를 삭제합니다:

```typescript
const deletePostMutation = useMutation(deletePost, {
  onSuccess: () => {
    queryClient.invalidateQueries('posts');
  },
});

// 사용 예
deletePostMutation.mutate(postId);
```

deletePost는 데이터를 삭제하는 비동기 함수입니다[1][2].

모든 mutation 작업 후에는 queryClient.invalidateQueries를 호출하여 관련 쿼리를 무효화하고 데이터를 새로 가져옵니다[1][2][3]. 이를 통해 서버와 클라이언트의 데이터 상태를 동기화할 수 있습니다.

Citations:
[1] https://frontyun.com/react-query%EC%99%80-typescript%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-crud-%EA%B5%AC%ED%98%84-%EB%A7%88%EC%8A%A4%ED%84%B0%ED%95%98%EA%B8%B0/
[2] https://han-co.tistory.com/34
[3] https://www.elancer.co.kr/blog/detail/279
[4] https://hong-jh.tistory.com/entry/React-Query-%EC%8B%A4%EB%AC%B4-%EB%8F%84%EC%9E%85
[5] https://velog.io/@superlipbalm/full-stack-typescript-with-trpc-and-react
[6] https://junheedot.tistory.com/entry/%EB%83%85%EB%8B%A4-%EC%8B%9C%EC%9E%91%ED%95%98%EB%8A%94-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%BF%BC%EB%A6%AC-%EC%98%88%EC%A0%9C%ED%8E%B8
[7] https://0biglife.tistory.com/entry/React-Query
[8] https://github.com/ssi02014/react-query-tutorial