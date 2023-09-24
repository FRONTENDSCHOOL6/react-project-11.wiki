
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/90172574/07cdbbef-6299-4def-b312-d7835d86cf61)

UserHeader.jsx
```jsx
import { Link } from 'react-router-dom';
import styles from './UserHeader.module.css';
import HeaderImage from "@/assets/MainHeader/mainheader_logo.png"

function UserHeader() {
  return (
    <header className={styles.account__header}>
      <h1 className='a11yHidden'>타잉 로고</h1>
      <Link to='/'>
        <img
          src={HeaderImage}
          className={styles.header__img}
          alt='tving'
        />
      </Link>
    </header>
  );
}

export default UserHeader;
```
- 로고 이미지가 있는 헤더컴포넌트를 구현하였다
- 웹 접근성을 높이기 위해 'a11yHidden' 클래스를 넣고 h1 태그로 로고에 대한 설명을 제공하였다
- React Router의 Link 통해 '/' 경로로 이동한다