### input 컴포넌트 활용 (RegistInput.jsx)
---

```jsx
import { forwardRef, useId } from "react";
import { func, node, oneOf, string } from "prop-types";
import styles from "./RegistInput.module.css";

function RegistInput(
  { type, name, label, placeholder, defaultValue, onChange, onBlur, children },
  ref
) {
  const id = useId();

  return (
    <div className={styles.input__wrapper}>
      <label htmlFor={id} className="a11yHidden">
        {label}
      </label>
      <input
        className={styles.input}
        type={type}
        name={name}
        id={id}
        placeholder={placeholder}
        defaultValue={defaultValue}
        onChange={onChange}
        onBlur={onBlur}
        ref={ref}
      />
      <div className={styles.user__input__buttons}>{children}</div>
    </div>
  );
}
const RegistInputRef = forwardRef(RegistInput);

...

export default RegistInputRef;
```
- 아이디, 비밀번호, 비밀번호 확인, 이메일 input 에 재사용 가능한 입력 컴포넌트를 만들었다 
- 여러 props를 받아 사용자의 요구에 따라 동작을 변경할 수 있도록 하였다.

<br>

### 입력한 값이 없을 때 onBlur함수
---

```jsx
  const handleBlur = (name) => {
    const { username, passwordConfirm } = formState;

    if (name === "username" && username === "") {
      setUsernameInfo("입력한 값이 없어요");
      setUsernameIsred(true);
    }

    if (name === "passwordConfirm" && passwordConfirm === "") {
      setPwconfirmInfo("입력한 값이 없어요");
      setPwConfirmIsred(true);
    }
  };
```
- 아이디와 패스워드, 패스워드 확인 필드가 비어있는데 사용자가 정보를 입력하지 않고 다른 곳으로 넘어간다면 경고 메시지를 표시하도록 상태를 변경하였다
-  입력 값이 없음을 사용자에게 알려주도록 구현하였다

<br>

### 유효성 검사 함수를  validation.js 으로 분리하여 적용
---
```js
export function UsernameReg(text) {
  const re = /^[a-z\d]{6,12}$/;
  return re.test(String(text));
}

export function PasswordReg(text) {
  const re =
    /^(?=.*[a-zA-Z])(?=.*[0-9])(?=.*[~!@#$%^&*])[a-zA-Z0-9~!@#$%^&*]{8,15}$/;
  return re.test(String(text));
}

export function EmailReg(email) {
  const emailRegex = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;
  return emailRegex.test(String(email));
}
```
- 유효성 검증 로직을 분리하여 관리하였다 
- 이후 회원가입 페이지에 import하여 적용하였다

<br>

### 유효성 검사 함수
---

```jsx
// 유효성 검사 함수
  const handleValidate = (name, value) => {
    const { password } = formState;

    // username 유효성 검사 실패
    if (name === "username" && !UsernameReg(value)) {
      setUsernameInfo(
        "영문 소문자 또는 영문소문자, 숫자 조합 6~12 자리로 입력해주세요"
      );
      setUsernameIsred(true);
      setIsValid(false);
      return;
    }

    // username 유효성 검사 통과
    if (name === "username" && UsernameReg(value)) {
      setUsernameInfo("영문 소문자 또는 영문 소문자, 숫자 조합 6~12자리");
      setUsernameIsred(false);
      setIsValid(true);
      return;
    }

    // password 유효성 검사 실패
    if (name === "password" && !PasswordReg(value)) {
      setPasswordInfo(
        "영문, 숫자, 특수문자 (~!@#$%^&*) 조합 8~15 자리 로 입력해주세요."
      );
      setPasswordIsred(true);
      setIsValid(false);
      return;
    }

    // password 유효성 검사 성공
    if (name === "password" && PasswordReg(value)) {
      setPasswordInfo("");
      setPasswordIsred(false);
      setIsValid(true);
      return;
    }

    ...
}
```
- 각 필드에 대해 조건에 만족하는지 검사하고, 그에 따라 상태를 업데이트하도록 하였다
- 경우에 따라 상태를 업데이트하고 안내 문구가 보이도록 만들어서 사용자에게 정확한 피드백을 제공하도록 하였다

```jsx
  <p
          className={`${styles.regist__info} ${usernameIsred && styles.isred}`}
        >
          {usernameInfo}
        </p>
```

<br>

### 체크박스 상태 관리
---

![체크박스 전체동의](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/90172574/8e9366a0-212f-4dfe-8970-87ca842b8362)



```jsx
...
 const handleSnsInfo = () => {
    if (snsInfo === false) {
      setSnsInfo(true);
    } else {
      setSnsInfo(false);
    }
  };

  useEffect(() => {
    if (
      ageAgree === true &&
      requiredService === true &&
      requiredInfo === true &&
      optionalInfo === true &&
      marketingInfo === true
    ) {
      setAllChecked(true);
    } else {
      setAllChecked(false);
    }
  }, [ageAgree, requiredService, requiredInfo, optionalInfo, marketingInfo]);

...
```
- 각 체크박스 항목에 대해 개별적으로 상태를 관리하였다
- 체크박스 항목을 모두 관리하는 allChecked 상태를 관리하여 한 번에 모든 선택사항이 체크될 수 있도록 구현하였다
-  useEffect를 사용하여  '모두 동의' 와 마케팅 정보'의 체크 시 상태가 업데이트 되도록 하였다 
- 모두 동의' 버튼을 누르면 모든 항목이 선택되며, 반대로 다른 항목에서 선택을 해제하면 '모두 동의'도 해제도록 구현하였다. 
- 마케팅 정보 동의 시에는 알림, 메일, sns의 상태가 업데이트 될 수 있도록 하였다
### 체크박스 구현에서 아쉬운 점
 비슷한 함수가 많거나 코드가 중복되는 부분이 많은데 이것을 분리하거나 줄이지 못한 점이 아쉽다.

<br>

### 회원가입 완료 및 실패 시 처리
---
```jsx
const handleRegist = async (e) => {
    e.preventDefault();
    // PocketBase SDK 요청
    try {
      await pb.collection("users").create({
        ...formState,
        emailVisibility: true,
      });
      navigate("/user/RegistComplete");
    } catch (error) {
      toast.error("회원가입에 실패했습니다.", {
        icon: "🚨",
        ariaProps: {
          role: "alert",
          "aria-live": "polite",
        },
      });
    }
  };
```
- pocketbase SDK를 사용하였다
- pockethost를 사용하여 회원가입 시 사용자 정보가 저장될 수 있도록 하였다 
- 성공시 useNavigate를 활용하여 회원가입 완료 페이지로 이동할 수 있도록 하였다
- 회원가입 실패 시 react-toast를 활용하여 실패 안내창이 뜨도록 하였다

<br>

### 모달창 구현
---

![모달창 및 회원가입 완료](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/90172574/551f2811-06dc-455a-9a1b-1862f3df4bc5)


```jsx
function RegistModalBase({ isOpen = false, onClose = false, title, children }) {
  useEffect(() => {
    if (isOpen) {
    document.body.style.overflow = "hidden";
    }
    return () => {
      document.body.style.overflow = "auto";
    };
  }, [isOpen]);
  return (
    <ReactModal
      isOpen={isOpen}
      onClose={onClose}
      ...
      <header className={style.modal__header}>
        <h1 className={style.modal__title}>{title}</h1>
        <button
          type="button"
          className={style.modal__close__button}
          onClick={onClose}
          aria-label="Close"
        >
          <img src={closebutton} alt="닫기" />
        </button>
      </header>
      <div className={style.modal__content}>{children}</div>
    </ReactModal>
  );
}
```
- react-modal 라이브러리를 이용해서 서비스 이용약관, 개인정보 동의 안내 등의 정보를 담은 모달창을 구현하였다
- RegistModalBase 컴포넌트를 만들고 children prop을 받아 재사용성 할 수 있도록 하였다

<br>

### 회원가입 완료페이지 

![회원가입 완료](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/90172574/47e7e582-0343-4f87-868d-cc526f6bd5d6)

---
- react-router-dom, framer-motion 라이브러리를 사용하여 회원가입 완료 페이지를 구현하였다
- useNavigate 훅을 사용하여 로그인 페이지로 이동하는 기능을 구현하였다.
- framer-motion 라이브러리를 사용하여 이미지와 텍스트에 애니메이션 효과를 부여하였다