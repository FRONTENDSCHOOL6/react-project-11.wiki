## 🚨 이슈 상황
- `body`에 지정하지 않은 `overflow:hidden` 이 설정되어 있습니다.
- `!important` 키워드를 사용해도 사라지지 않습니다.
- 창이 작아져도 스크롤이 발생하지 않아 콘텐츠가 가려지는 문제가 발생합니다.

![모달이슈1](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/090b838e-3749-437e-9631-9a5c09080aa8)

## 🤔 이슈 원인
- Spinner 컴포넌트를 사용 중인 페이지만 이슈가 발생하였습니다.
- Spinner 컴포넌트는 `react-modal`을 사용하여 만들어진 컴포넌트로, 로딩 상태값에 따라 화면에 로딩 이미지를 렌더링 합니다.
- react-modal은 모달 부분 때문에 body에 overflow:hidden을 지정합니다.(갓동균님 어드바이스🥹🫶)

![로딩중](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/3eb8763a-83c2-4155-83bc-154802ee7739)

- 사진처럼 컴포넌트를 return할 경우 컴포넌트가 열리진 않았어도 항상 마운트 된 상태여서 `body`에 `overflow:hidden`이 지정된 상태였습니다.
<img width="503" alt="모달이슈2" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/c5c6bbf9-d7e3-4e56-9de7-7a5b1da6aec4">

## 💡 해결 방안
- 상태에 따라 Spinner 컴포넌트를 마운트하도록 합니다.
<img width="521" alt="모달이슈3" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/3c435ee2-723a-4a4f-ad9e-89e611de28d4">


🫶 함께 고민하고 해결해주신 조원분들 감사합니다. 최고!👍