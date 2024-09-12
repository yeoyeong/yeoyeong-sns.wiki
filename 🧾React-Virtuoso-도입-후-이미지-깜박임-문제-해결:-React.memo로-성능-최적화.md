> AS-IS

React Virtuoso를 도입하면서 가상화로 긴 리스트를 효율적으로 처리할 수 있게 되었지만, 스크롤할 때마다 컴포넌트가 재렌더링되는 문제가 발생했습니다. 특히, `Image` 컴포넌트의 `lazy loading` 기능으로 인해 이미지가 다시 로드되면서 화면이 깜박이는 현상이 나타났습니다. 이를 해결하여 부드러운 스크롤링과 깜박임 없는 사용자 경험을 제공하는 것이 목표였습니다.

| 가상화 | 문제 화면|
|----------|----------|
| ![다운로드](https://github.com/user-attachments/assets/f9a4c845-b609-4f50-8b66-9ab94ba8dcf5) | ![화면깜박임 현상](https://github.com/user-attachments/assets/60f6e8c7-00e4-438f-959e-a5222fb12578) |


> Challenge

스크롤할 때마다 컴포넌트가 불필요하게 재렌더링되는 이유는 Virtuoso의 가상화 방식 때문이었습니다. 이를 해결하기 위해 `React.memo`를 도입하여, 이전과 동일한 `props`일 경우 컴포넌트가 재렌더링되지 않도록 최적화했습니다. `React.memo`에 커스텀 비교 함수로 `data`의 `length` 값이 변경되지 않는 한 컴포넌트가 다시 렌더링되지 않도록 했습니다. 이렇게 함으로써 `lazy loading`으로 인한 깜박임 문제를 해결할 수 있었습니다.

```jsx
export default React.memo(PostCard, (prevProps, nextProps) => {
  return (
    prevProps.length === nextProps.length &&
    isEqual(prevProps.data, nextProps.data)
  );
});
```

TO-BE : 

**결과**

`React.memo`와 `isEqual`을 결합해 성능 문제를 해결했습니다. 동일한 props일 경우 컴포넌트가 재렌더링되지 않아 불필요한 렌더링이 방지되었고, 데이터가 변경된 경우에는 컴포넌트가 정상적으로 다시 렌더링이 이루어지도록 했습니다.

| 최적화 전 | 최적화 후 |
|----------|----------|
| ![item reactmemo감싸기 전](https://github.com/user-attachments/assets/60f1fd2c-34f1-4452-92da-79cac661537c) | ![items reactmemo감싼 후](https://github.com/user-attachments/assets/f46b4ca3-0a41-46df-8089-fb7fe7cf55ac)|
| 평균 3.0ms ~ 15.6ms | 평균 0.1ms ~ 0.2ms |

- 최적화 전: 한 번의 스크롤 이벤트마다 평균 3.0ms에서 15.6ms의 렌더링 시간이 발생했고, 그 결과 깜박임 현상이 자주 발생했습니다.
- 최적화 후: React.memo 적용으로 렌더링 시간이 0.1ms에서 0.2ms로 감소하였으며, 깜박임 현상이 완전히 사라졌습니다.

재렌더링 횟수는 40% 이상 줄어들었으며, 스크롤 시 발생하던 성능 문제도 해결되었습니다.
이를 통해 Virtuoso의 가상화 기능을 유지하면서도 이미지 레이지 로딩 중 깜박임 현상이 사라졌고, 부드럽고 안정적인 사용자 경험을 제공할 수 있게 되었습니다.