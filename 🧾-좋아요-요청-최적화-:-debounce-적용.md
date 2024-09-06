## 개요
여러 번의 좋아요 클릭으로 인해 서버에 부하가 발생할 수 있는 상황을 방지하기 위해 디바운싱 기법을 도입하였습니다.

| 로그인 | 회원가입 |
|----------|----------|
| ![login](https://github.com/user-attachments/assets/d2e62418-8804-4928-8696-5393e7834747) | ![signup](https://github.com/user-attachments/assets/c2fb3dba-34ea-4021-8467-e0c444280eaf) |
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