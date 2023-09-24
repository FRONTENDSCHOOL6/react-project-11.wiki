### 버튼 컴포넌트 
---
AccountButton.jsx
```jsx
import { NavLink } from 'react-router-dom';
import { bool, number, string } from 'prop-types';
import AccountImage from '@/assets/Account/account_icons';
import styles from './AccountButton.module.css';

const buttons = [
  {
    id: 1,
    text: 'TAING ID로 시작하기',
    alt: '타잉 아이콘',
    image: AccountImage.tvingIcon,
    link: '/user/taingLogin',
    isService: true,
  },
  {
    id: 2,
    text: '네이버로 시작하기',
    alt: '네이버 아이콘',
    image: AccountImage.naverIcon,
    link: '#',
    isService: false,
  },
...
```

```jsx
...
function AccountButtonLIst() {
  return (
    <div>
      {buttons.map((button) => (
        <AccountButton
          key={button.id}
          image={button.image}
          text={button.text}
          link={button.link}
          isService={button.isService}
          id={button.id}
        />
      ))}
    </div>
  );
}
```
- 계정 선택 시 재사용 할 수 있는 버튼 컴포넌트 구현하였다
- 버튼 안의이미지를 엔트리 파일로 한 곳에서 관리하고 가져오도록 하였다

```jsx
import tvingIcon from './account_icon_id_tving.svg';
import naverIcon from './account_icon_id_naver.svg';
import kakaoIcon from './account_icon_id_kakao.svg';
import facebookIcon from './account_icon_id_facebook.svg';
import twitterIcon from './account_icon_id_twitter.svg';
import appleIcon from './account_icon_id_apple.svg';
import cjIcon from './account_icon_id_cj.png';

const AccountImage = {
  tvingIcon,
  naverIcon,
  kakaoIcon,
  twitterIcon,
  facebookIcon,
  appleIcon,
  cjIcon 
};

export default AccountImage;
```
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/90172574/9506dcaf-edf1-41a5-9997-d60681224931)




