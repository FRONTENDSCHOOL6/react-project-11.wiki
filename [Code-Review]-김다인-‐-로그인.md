<br>

## 인증
```jsx
// AuthContext.jsx

...

function AuthProvider({ displayName = 'AuthProvider', children }) {
  const [authState, setAuthState] = useState(initialAuthState);

...

  const authValue = useMemo(
    () => ({
      ...authState,
      signUp,
      signIn,
      signOut,
      cancelMembership,
    }),
    [authState]
  );

  return (
    <AuthContext.Provider value={authValue} displayName={displayName}>
      {children}
    </AuthContext.Provider>
  );

}
```
- 로그인 인증 유지를 위한 AuthContext입니다.
- AuthContext는 로그인 정보가 필요한 페이지 컴포넌트에 사용자의 현재 로그인 상태를 전달합니다.
- AuthContext는 로그인 정보 뿐만 아니라 로그인, 로그아웃, 회원 가입, 회원 탈퇴를 위한 함수도 제공합니다.

<br>

## 로그인 하기


![로그인](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/05fa46b6-c64b-43be-994d-c6d4765632c3)



```jsx
// AuthContext.jsx

 const signIn = async (usernameOrEmail, password) => {
    const response = await pb
      .collection('users')
      .authWithPassword(usernameOrEmail, password);
    return response;
  };

```
- pocketbase가 제공하는 SDK를 사용하여 로그인 함수를 구현하였습니다. 


```jsx
// TvingLogin.jsx

function TvingLogin() {

...

const handleLogin = async (e) => {
    e.preventDefault();

    const { id, password } = formState;

    if (id === '') {
      alert('아이디를 입력해주세요.');
      return;
    }
    if (password === '') {
      alert('비밀번호를 입력해주세요.');
      return;
    }

    try {
      setModal(true);
      await signIn(id, password);
      setModal(false);
      navigate('/home');
    } catch (error) {
      const errorMessage =
        '일치하는 회원정보가 없습니다.\n이용하시는 계정 유형(TVING ID/CJ ONE/SNS)과\n아이디, 비밀번호를 다시 확인해주세요.';
      alert(errorMessage);
      setModal(false);
    }
  };

...

}
```
- 사용자가 로그인하기 버튼을 클릭하면 서버와의 통신이 이루어지는 동안 loading spinner가 dialog로 뜹니다.
- 사용자의 가입 정보가 서버의 정보와 일치하면 메인 페이지로 이동합니다.
- 사용자의 가입 정보가 서버와의 정보와 불일치하면 안내창이 뜹니다.
