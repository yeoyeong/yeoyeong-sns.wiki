> AS-IS 

성공 시 `queryClient.invalidateQueries`를 호출하여 캐시된 데이터를 무효화하고 새롭게 가져오는 방식으로 UI를 업데이트했습니다. 

**Before**
> 

```jsx
    onSuccess: () => {
       queryClient.invalidateQueries({ queryKey: ['post_likes'] });
    },
```

그러나 버튼 클릭 시 UI가 바로바로 업데이트되지 않아 사용자 경험이 떨어지는 문제가 있었습니다. 이 방식은 API 응답을 기다려야만 UI가 업데이트되므로 반응 속도가 느렸습니다.

> Challenge

문제를 해결하기 위해, 비동기 작업이 완료되기 전 UI를 먼저 업데이트하는 낙관적 업데이트(Optimistic Update)를 적용하려고 했습니다. 이를 통해 사용자 인터페이스가 더 빠르게 반응하게 할 수 있으며, API 요청이 성공할 것이라고 가정하고 UI를 미리 업데이트합니다. 만약 요청이 실패하면 상태를 원래대로 롤백해야 하는데, 이를 고려하여 `onMutate`, `onError`, `onSettled` 콜백을 적절히 활용하는 방식으로 기술적인 해결책을 마련했습니다.

> TO-BE

리팩토링 후, `onMutate`에서 낙관적 업데이트를 적용하여 사용자가 좋아요 버튼을 클릭하면 즉시 UI에 반영되도록 했습니다. 이 과정에서 이전의 좋아요 상태를 백업(`previousLikes`)하여, 오류 발생 시 `onError`에서 이를 롤백할 수 있도록 했습니다. 마지막으로, `onSettled`에서 쿼리를 무효화하여 비동기 작업이 완료된 후 최신 데이터를 가져오도록 했습니다.

이로써 버튼 클릭 시 UI가 즉각적으로 반응하게 되어 사용자 경험이 크게 개선되었습니다.

**After**
> 

```jsx
onMutate: async (payload: LikePayload) => {
      await queryClient.cancelQueries({
        queryKey: ['post_likes', payload.post_id],
      });
```

```jsx
onError: (error, payload, context) => {
      queryClient.setQueryData(
        ['post_likes', payload.post_id],
        context?.previousLikes
      );
    },
```

```jsx
onSettled: (data, error, variables) => {
      queryClient.invalidateQueries({
        queryKey: ['post_likes', variables.post_id],
      });
    },
```