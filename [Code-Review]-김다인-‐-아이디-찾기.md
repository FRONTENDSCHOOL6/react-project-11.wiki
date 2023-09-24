## 아이디 찾기

사용자의 ID를 이메일로 찾을 수 있습니다.

![아이디찾기](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/c4e685db-b692-4c1e-9622-604597bc900f)

<br>

## validation
```js
export function EmailReg(email) {
  const emailRegex = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;
  return emailRegex.test(String(email));
}
```
- 사용자가 이메일 양식으로 입력했는지 validation 하는 유틸 함수 `EmailReg`를 구현하였습니다.

<br>

## FindUserContext
```jsx
import { createContext, useMemo, useState } from 'react';
import { string, node } from 'prop-types';

export const FindUserContext = createContext();

const initialState = {
  email: null,
  id: null,
  username: null,
};

function FindUserProvider({ displayName = 'FindUserProvider', children }) {
  const [findUserState, setFindUserState] = useState(initialState);
  const FindUser = useMemo(
    () => ({
      ...findUserState,
      updateFindUserState: (records) => {
        setFindUserState((state) => ({
          ...state,
          ...records,
        }));
      },
    }),
    [findUserState]
  );

  return (
    <FindUserContext.Provider value={FindUser} displayName={displayName}>
      {children}
    </FindUserContext.Provider>
  );
}

FindUserProvider.defaultProps = {
  displayName: 'FindUserProvider',
};

FindUserProvider.propTypes = {
  displayName: string,
  children: node.isRequired,
};

export default FindUserProvider;
```

- 아이디 찾기 페이지에서 서버로 부터 받은 사용자 정보를 결과 페이지와 공유하기 위해 FindUserContext 를 구현하였습니다.
  - 아이디 찾기에 성공하면 FindUserContext에 사용자의 정보가 저장되고, 결과 페이지로 이동됩니다.
  - 이때 페이지 이동이 발생해도 사용자의 정보를 context로 부터 공급받아 결과 아이디를 렌더링 할 수 있습니다.
  ![Image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/a94ea9bb-fab5-49e1-b156-2f9ce3a30c49)

