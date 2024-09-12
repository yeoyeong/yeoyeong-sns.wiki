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

sharp가 정상 동작하지 않으면 기존 이미지를 사용하게 처리

![image (1)](https://github.com/user-attachments/assets/c362bcb7-8ac7-4350-8a29-7363a702bc57)

약 **44.38%** 최적화