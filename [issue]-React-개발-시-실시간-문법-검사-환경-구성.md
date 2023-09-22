## 🚨 이슈 상황
- React 개발 중 실시간으로 접근성 검사가 가능하도록 환경을 구성하고자 합니다.
- 구성 방법은 질의응답에 올라온 답변 중 `axe-core/react`를 채택합니다.
- [답변의 방식](https://www.notion.so/9169b22826b140d2afede786395752dc?v=47474d3989e04f52a4365583a6c2bb40&p=af645bfd53254082839e9fcc729d011d&pm=c)으로 환경을 구성하였으나 검사 기능이 제대로 작동하지 않습니다.
  - 사진 상의 메세지만 출력할 뿐 다른 오류에는 반응하지 않습니다.
- 오류 경로로 `ko.json` 파일을 넣어주어도 파일을 인식하지 못합니다.
![2023-09-22_23-15-42](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/49f43e1e-45d4-4fed-90ab-2487dd8444fb)

## 🤔 이슈 원인 & 해결 방안

- `ko.json` 파일 인식은 `axe-core`가 devDependencies에 설치되어 있어야 인식 가능합니다.

  - 따라서 `npm i -D axe-core`로 `axe-core`도 설치해주어야 합니다.

- `axe-core` 실행은 전체적인 DOM을 생성하는 main.jsx에서 합니다.
![2023-09-22_23-21-20 png](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/7a8e2381-4aba-40e5-94c5-a4084b71b36b)

<br>

***

**🌟 해당 이슈는 4조의 이호 님께서 해결하여 공유해주신 방법임을 명시합니다. 감사합니다. 🙇**

<br>
<br>
