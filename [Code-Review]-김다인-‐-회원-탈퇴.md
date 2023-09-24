## 회원 탈퇴
회원 탈퇴 페이지를 구현하였습니다.

<br>

![회원탈퇴](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/e436b52b-2523-4f5c-aac0-4b72833e6e6f)

```jsx
// CancelMembership.jsx

function CancelMembership() {
  const [isChecked, setIsChecked] = useState(false);
  const [modal, setModal] = useState(false);
  const navigate = useNavigate();

  // 이용중 상품 포기 동의 체크
  const handleIsChecked = () => setIsChecked(!isChecked);

  // 회원 탈퇴 취소
  const handleCancel = () => navigate('/home');

  // 회원 탈퇴
  const handleCancelMembership = async () => {
    const cancelConfirmMessage =
      '확인을 누르시면 회원 탈퇴가 완료됩니다. \n 정말로 탈퇴하실 건가요?';

    if (confirm(cancelConfirmMessage)) {
      if (pb.authStore.model) {
        try {
          setModal(true);
          await pb.collection('users').delete(pb.authStore.model.id);
          alert('회원 탈퇴에 성공하였습니다. 시작 화면으로 이동합니다.');
          setModal(false);
          navigate('/Account');
        } catch (error) {
          setModal(false);
          throw new Error(error);
        }
      }
    }
  };

  return (
    <>
      <Helmet>
        <title>티빙 | 언제 어디서나 티빙</title>
      </Helmet>
      <UserTitle title='회원탈퇴' sidePosition />
      <section>
        <h3 className='a11yHidden'>회원 탈퇴 시 유의사항</h3>
        <UserTitleDescription description={description} />
        <UserCancelDescriptionList />
      </section>
      <section>
        <UserUsingProductTable />
        <CheckboxRounded
          checked={isChecked}
          label='정기 결제 해지와 이용중이던 상품 포기에 동의합니다.'
          onChange={handleIsChecked}
          isCenter
        />
        <div className={style.user__cancleMembership__button__wrapper}>
          <UserButtonShort
            text='확인'
            color='white'
            onChange={handleCancelMembership}
          />
          <UserButtonShort text='취소' color='black' onChange={handleCancel} />
        </div>
      </section>
      <Spinner message='탈퇴 중입니다.' isOpen={modal} />
    </>
  );
}

export default CancelMembership;
```
- 탈퇴 확인 버튼을 누르면 사용자의 확인을 한 번 더 받는 alert이 뜹니다.
- 사용자가 승인하면 회원 탈퇴가 완료되고 사용자를 온보딩 페이지로 보냅니다.
- 로컬스토리지와 서버에서 사용자의 데이터가 사라진 것을 확인하였습니다.

<br>

## 페이지 보호
- 로그인 사용자만 접근 가능합니다.

![Image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/6b1dbaf1-d110-4034-8b3e-a7dcd16d6080)

- 취소 버튼을 누르면 메인 페이지로 이동합니다.

![Image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/b0de2097-aa0d-4002-b8b5-aef4cd4e8add)





 