<br>

# 🩵최종 점검🩵

🧑‍💻 선생님께서 배포사이트를 보시며 수정할 점과 수정 방법을 알려주시는 방식으로 진행 되었습니다.

🔗 [발표자료](https://www.canva.com/design/DAFvXwj_9G0/LPpidrfVKb876IYg_sfsEA/edit?ui=eyJHIjp7fX0)

🔗 [배포사이트](https://taingeleven.netlify.app/)


<br>

## 🧐 수정 사항

### 🔍 className이 false?

- **수정 사항**
  - `className`에 논리 연산자를 사용하였을 때, `className`이 `false`나 `true` 가 되는 현상.

![01](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/c9a3ef41-b24d-44fc-b3a1-0d81ee375578)

<br>

- **수정 방법**
  - 조건문으로 `false`나 `ture`일 때 빈 문자열 값이 될 수 있도록 한다.

```jsx
// 수정 전
className={${isPasswordVisible && style.visible__active}`}

// 수정 후
const isVisibleClassName = isPasswordVisible ? style.visible__active : '';
className={`${style.password__visible} ${isVisibleClassName}`.trim()}
```
![01-2](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/0ed2ab80-e605-4ea4-9fd2-c7c5771203e7)

<br>

***

<br>


###  🔍 대체 텍스트 중복

- 수정 사항
  - 대체텍스트와 프로그램 제목이 같아서 스크린리더 사용자는 같은 내용을 중복하여 듣게 됨.
    
![02-1](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/21f8e100-894c-496d-8508-05a4e4c7b006)

<br>

- 수정 방법
    - 제목에는 내용이 alt에는 표현이 들어가야함.
    - alt를 빈문자로 설정.
 

![02-3](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/0b6310ab-2db7-4027-b2d9-d246bbdf8983)

![02-2](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/619ffb9d-0b2f-4612-a81b-df63ed22958a)

<br>
<br>


<br>

***

<br>

    
### 🔍 swiper 작동 버튼은 div 가 아닌 button

- 수정 사항
  - swiper 목록 넘기는 버튼을 div로 할 경우 tabindex도 줘야하고 이벤트도 줘야함.
    
![03](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/96db77cd-d8d9-437b-a4d4-3f5b5f05e5f6)

<br>

- 수정 방법
  - div를 button으로 바꾸면 수고가 덜 들어감.
  - 코칭 제한 시간으로 코드 수정까지는 어려웠음.
   


 
<br>
<br>