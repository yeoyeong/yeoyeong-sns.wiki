## 개요
한 페이지에 여러 게시물과 사진을 내보내기 때문에 성능 개선을 위해 `Lazy Loading`을 구현



### 구현 과정

`useOnScreen.ts` 

특정 요소가 viewport(화면)에 현재 보이고 있는지를 확인하기 위해 `Intersection Observer API`를 활용한 커스텀 React 훅을 만듬

```jsx
const observer = new IntersectionObserver(
  ([entry]) => setIntersecting(entry.isIntersecting)
);
```

- **`entry`**: 관찰 중인 요소의 교차 정보를 담고 있는 객체
- **`entry.isIntersecting`**: 요소가 viewport와 교차하고 있는지를 나타내는 **boolean**


<br/>

```jsx
observer.observe(ref.current);
```

- **`observer.observe(ref.current)`**: 대상 요소에 대한 관찰을 시작합니다.

<br/>

**cleanup**

```jsx
return () => {
  if (ref.current) {
    observer.unobserve(ref.current);
  }
};
```

컴포넌트가 언마운트되거나 `ref`가 변경될 때 관찰을 중지

<br/>

**전체코드**

```jsx
import { useEffect, useState } from 'react';

function useOnScreen(ref) {
  const [isIntersecting, setIntersecting] = useState(false);

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => setIntersecting(entry.isIntersecting)
    );
    if (ref.current) {
      observer.observe(ref.current);
    }
    return () => {
      if (ref.current) {
        observer.unobserve(ref.current);
      }
    };
  }, [ref]);

  return isIntersecting;
}

export default useOnScreen;

```

<br/>

**ImageLoader Component 작성**

```jsx
import React, { CSSProperties, useMemo, useRef } from 'react';
import Image, { StaticImageData } from 'next/image';
import useOnScreen from '../lib/hooks/useOnScreen';

type Props = {
  src: string | StaticImageData;
  alt: string;
  width: number;
  height: number;
};
function ImageLoader({ src, alt, width, height }: Props) {
  const ref = useRef(null); 
  const isVisible = useOnScreen(ref); 

  const imageStyle: CSSProperties = useMemo(
    () => ({
      width: '430px',
      height: 'auto',
      objectFit: 'cover',
    }),
    []
  );

  return (
    <div ref={ref}>
      {isVisible && (
        <Image
          src={src}
          alt={alt}
          width={width}
          height={height}
          className='h-64 w-[430px] object-cover'
          style={imageStyle}
        />
      )}
    </div>
  );
}

export default ImageLoader;
```

- **`ref={ref}`**: `ref`가 `div` 요소에 할당되어 해당 요소가 화면에 보이는지 감시합니다.
- **`isVisible && <Image />`**: `isVisible`이 `true`일 때만 이미지가 렌더링됩니다.

<br />

### **결과**

이미지가 화면에 보일 때만 요청을 통해 이미지를 로드합니다.

![Lazy Loading](https://github.com/user-attachments/assets/d9d68ef6-b201-498c-b740-10cac1ad2727)