> AS-IS

해결하려고 하는 문제:
폼 유효성 검사 로직을 재사용 가능하도록 만들고, 중복되는 코드를 줄이면서도 각 필드에 적절한 유효성 검사를 적용할 수 있는 방식이 필요했습니다. 또한, 오류 메시지 처리까지 간소화하여 유지보수성을 높이려 했습니다.

만들고 싶은 기능:
각 입력 필드에 재사용 가능한 컴포넌트를 적용하여, 다양한 유효성 검사와 오류 처리를 하나의 컴포넌트로 처리할 수 있는 시스템을 구현하고자 했습니다. 이를 통해 폼의 유연성을 높이고, 유효성 검사가 명확하게 동작하도록 만들고자 했습니다.

<br/>

> Challenge

폼 유효성 검사는 각 필드마다 달라질 수 있으므로, react-hook-form의 register 기능을 활용해 유효성 검사 로직을 재사용할 수 있는 컴포넌트를 만들어야 한다고 생각했습니다. 또한, 오류 메시지 처리를 자동화할 방법을 고민했고, 동적 스타일링을 통해 오류가 있을 때와 없을 때의 UI를 차별화하려 했습니다.

InputField라는 재사용 가능한 컴포넌트를 만들었고, react-hook-form의 register 함수와 validation 객체를 사용해 각 필드에 필요한 유효성 검사를 동적으로 적용했습니다. 또한, 유효성 검사 실패 시 자동으로 오류 메시지를 표시하고, 오류가 있는 경우 스타일을 변경하여 사용자가 쉽게 인식할 수 있도록 했습니다.

**Props**

```jsx
type Props = {
  label?: string; // 라벨 (필수는 아님)
  type?: string; // input 타입 (기본값은 'text')
  register: UseFormRegister<any>; // react-hook-form의 register 함수
  name: string; // input 필드의 이름
  validation?: object; // 유효성 검사 규칙을 담는 객체
  placeholder?: string; // placeholder 텍스트
  error?: FieldError; // 에러 메시지를 위한 react-hook-form의 FieldError 타입
};
```
**에러 처리 및 Input 부분**
```jsx
<div className='mb-4'>
      <input
        className={`w-48 rounded-3xl border bg-transparent py-1 pl-6 ${
          error
            ? 'border-error-100 placeholder-error-100' // 에러가 있을 때 적용되는 클래스
            : 'border-gray-300 placeholder-gray-300' // 에러가 없을 때 적용되는 클래스
        } w-full font-semibold`}
        type={type} // 전달받은 input 타입 (ex. 'text', 'password')
        {...register(name, validation)} // react-hook-form의 register로 유효성 검사 적용
        placeholder={placeholder} // placeholder 값
      />
      {/* 에러 메시지 표시 */}
      {error && <p className='ml-3 text-xs text-red-500'>{error.message}</p>}
</div>
```



<br/>

> TO-BE

InputField 컴포넌트를 사용하여 폼 입력 필드를 보다 간단하게 재사용할 수 있게 되었으며, 유효성 검사 로직도 하나의 컴포넌트에서 처리할 수 있게 되었습니다. 또한, 유효성 검사 실패 시 오류 메시지를 간편하게 표시할 수 있어 사용자 경험도 개선되었습니다.

**사용 예시**
```jsx
<InputField
  name="password"
  type="password"
  register={register}
  validation={{
    required: '비밀번호를 입력해주세요',
    validate: {
      hasUpperCase: (value:string) => /[A-Z]/.test(value) || '대문자를 포함해야 합니다',
      hasLowerCase: (value:string) => /[a-z]/.test(value) || '소문자를 포함해야 합니다',
      hasNumber: (value:string) => /\d/.test(value) || '숫자를 포함해야 합니다',
      hasSpecialChar: (value:string) => /[!@#$%^&*(),.?":{}|<>]/.test(value) || '특수문자를 포함해야 합니다',
      notEasyPattern: (value:string) =>
        !/(\d)\1{2,}|123|abc|password|qwerty/.test(value) ||
        '비밀번호가 너무 간단합니다',
      notSimilarToUserId: (value:string) =>
        value !== getValues('userId') || '비밀번호가 아이디와 유사합니다',
    },
  }}
  placeholder="비밀번호"
  error={errors.password}
/>
```