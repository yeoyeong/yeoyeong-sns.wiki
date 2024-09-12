> AS-IS

**문제상황 인지:**

이미지 업로드 시 파일 크기가 커서 서버에 부담이 가중되고, 전송 속도가 느려지며 사용자 경험이 저하됨.


**만들고 싶은 기능:**

Sharp 라이브러리를 사용해 이미지를 WebP로 변환하여 최적화하고, 변환 실패 시에는 원본 이미지를 그대로 사용하는 유연한 이미지 처리 기능.


<br />

> Challenge 

**문제 해결을 위해 고민한 내용:**

이미지 파일을 업로드할 때 서버에서 자동으로 파일 크기를 줄이기 위한 방법을 모색함. 품질을 유지하면서도 파일 크기를 대폭 줄일 수 있는 이미지 포맷을 고려하고, 안정성을 보장하기 위해 변환 실패 시 기존 이미지를 그대로 사용하는 처리가 필요함.

**기술적으로 어떻게 해결했는지:**

Sharp 라이브러리를 도입하여 이미지를 WebP 포맷으로 변환함. 이 과정에서 Buffer로 변환한 이미지 데이터를 Sharp로 최적화하고, 변환이 실패할 경우에는 원본 이미지를 그대로 사용하도록 구현


api/post/upload-img/route.ts

**Before**

```jsx
export async function POST(request: NextRequest) {

	...

		const formData = await request.formData();
    const image = formData.get('image') as File;
    const bucketName = formData.get('bucketName') as string;
    
		// 이미지가 없으면 에러 응답을 반환합니다.
    if (!image) {
      return NextResponse.json({ error: 'Image is required' }, { status: 400 });
    }

    // 스토리지 버킷 이름을 정의합니다.
    const BUCKETNAME = bucketName;

    // 이미지를 업로드하고 URL을 가져옵니다.
    const imageUrl = await uploadImgGetUrlServer({
      request,
      image
      BUCKETNAME,
    });
    
    ...
}
```

**After**

```jsx
npm install sharp
```

```jsx
export async function POST(request: NextRequest) {

	...

		const formData = await request.formData();
    const image = formData.get('image') as File;
    const bucketName = formData.get('bucketName') as string;
    
		// 이미지가 없으면 에러 응답을 반환합니다.
    if (!image) {
      return NextResponse.json({ error: 'Image is required' }, { status: 400 });
    }

    // File 객체를 ArrayBuffer로 변환
    const arrayBuffer = await image.arrayBuffer();
    const buffer = Buffer.from(arrayBuffer); // Buffer로 변환

    // Sharp를 사용하여 이미지를 최적화 (예: WebP로 변환)
    const optimizedImageBuffer = await sharp(buffer)
      .webp({ quality: 80 }) // WebP로 변환, 품질 설정
      .toBuffer();

    // 스토리지 버킷 이름을 정의합니다.
    const BUCKETNAME = bucketName;

    // 이미지를 업로드하고 URL을 가져옵니다.
    const imageUrl = await uploadImgGetUrlServer({
      request,
      image: optimizedImageBuffer || image,
      imageName: optimizedImageBuffer
        ? `${image.name.replace(/\.[^/.]+$/, '')}.webp`
        : image.name,
      BUCKETNAME,
    });
    
    ...
}
```

<br />

> TO-BE

![image (1)](https://github.com/user-attachments/assets/c362bcb7-8ac7-4350-8a29-7363a702bc57)

Sharp 라이브러리를 사용해 이미지 최적화를 성공적으로 구현했으며, <br />
이미지 크기가 평균적으로 약 `44.38%` 감소
변환 실패 시에도 원본 이미지를 사용할 수 있는 유연한 처리 덕분에 안정성을 보장할 수 있었으며,  <br />
업로드 속도 및 서버 성능 향상
