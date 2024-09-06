## 개요
여러 번의 좋아요 클릭으로 인해 서버에 부하가 발생할 수 있는 상황을 방지하기 위해 디바운싱 기법을 도입하였습니다.

<br/>

> `use-debounce` 라이브러리에서 제공하는 훅인 `useDebouncedCallback`을 사용하여, 연속적인 함수 호출을 지연시켜 성능을 최적화하였습니다.

```jsx
  const likeHandler = useDebouncedCallback(async (payload: LikePayload) => {
    if (!payload.post_id) return;
    try {
      const { state } = await mutation.mutateAsync(payload);
      if (!state) setCount(prev => prev - 1);
      else setCount(prev => prev + 1);
    } catch (error) {
      console.log(error);
    }
  }, 300); // 300ms 디바운스 적용
```

> 결과

**Before**

| 요청 | 네트워크 요청 |
|----------|----------|
| ![좋아요 요청 ](https://github.com/user-attachments/assets/154d4d5c-c69e-4793-83dd-83ff7c46338f) | ![좋아요 요청 콘솔](https://github.com/user-attachments/assets/aca9a44e-e736-4329-ac85-47faae8f99ae) |

<br/>

**After**

| 요청 | 네트워크 요청 |
|----------|----------|
| ![좋아요 요청 ](https://github.com/user-attachments/assets/154d4d5c-c69e-4793-83dd-83ff7c46338f) | ![좋아요 수정 후 요청 콘솔](https://github.com/user-attachments/assets/0bf91ac9-278d-4ffb-b68f-b8545458f8be) |

<br/>