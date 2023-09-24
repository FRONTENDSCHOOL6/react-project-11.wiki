## 상세정보 
--- 

```
// handleModalToggle 함수와 onClick 이벤트 핸들러를 이용한 공유 기능
<div 
    className={sub.shareWrapper} 
    onClick={handleModalToggle}
    onKeyDown={handleModalToggle} 
    tabIndex="0" 
    role="button" 
>

//handleClick 함수와 onClick 이벤트 핸들러를 통해 구현된 좋아요 기
<button type='button' className={sub.likeButton} onClick={handleClick}>

// toggleExpand 함수와 onClick 이벤트 핸들러를 통해 구현된 설명란 확장기능
<button onClick={toggleExpand} type="button">{isExpanded ? "닫기" : "더보기" }</button>

// showSharePopup, setShowSharePopup, 그리고 모달 외부 클릭 시의 처리 로직으로 구현한 모달 창 제어 기능
<div 
    className={`${sub.sharePopupWrapper} ${showSharePopup ? sub.visible : ''}`} 
    onClick={(e) => e.stopPropagation()}
    onKeyDown={handleModalToggle} 
    tabIndex="0" 
    role="button"
>

```
### 주요기능
- 공유 기능: 공유 버튼을 클릭하면 다양한 SNS로 페이지 링크를 공유할 수 있습니다.
- 좋아요 기능: 좋아요 버튼을 클릭하면 좋아요 상태가 토글되며, "포스트가 찜 되었습니다."라는 알림이 일정 시간 동안 보여집니다.
- 설명란 확장: "더보기" 버튼을 클릭하면 설명란이 확장되어 전체 내용을 볼 수 있습니다.
- 모달 창 제어: 모달 창은 사용자의 인터랙션에 따라 열리거나 닫힙니다.
- SubPageTitle 컴포넌트는 주어진 record 데이터를 이용해 제목 영역을 구성하며, 사용자와의 인터랙션에 따라 동적으로 변화하는 여러 가지 기능들을 제공합니다.

![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/128280528/11f5c618-1f2d-4b68-9b2b-eaf306b9132b)

## 비디오 재생 
---

```
// handleSeasonSelect 함수와 onClick 이벤트 핸들러를 통해 구현한 시즌 선택 기능
<div key={index} onClick={() => handleSeasonSelect(seasonKey)}>
    {`${data.title} 시즌 ${index + 1}`} 
    {selectedSeasonKey === seasonKey && <span>✔</span>} 
</div>

// 각각의 버튼에 설정된 onClick 이벤트 핸들러를 통해 구현된 에피소드 정렬 기능 
<button type="button" className={selectedButton === "first" ? sub.clickFirst : sub.clickOn}
    onClick={() => {
        setEpisodeIndices([...episodeIndices].sort((a,b) => a - b));
        setSelectedButton("first");
    }}
>첫화부터</button>

<button type="button" className={`${selectedButton === "new" ? sub.clickNewBtn:  sub.clickOn} ${sub.clickNew} ${sub.buttonWithEffects}`}
    onClick={() => {
        setEpisodeIndices([...episodeIndices].sort((a,b) => b - a));
        setSelectedButton("new");
    }}>최신화부터</button>

// 체크박스의 페크 상태가 연속재생 기능의 on/off를 제어합니다.
<label className={sub.switch} htmlFor="s1">
   <span className={sub.sliderRound}> 연속재생</span>
   <input type="checkbox" id="s1"/>
</label>

//showModal, setShowModal, 그리고 모달 외부 클릭 시 처리 로직으로 구현한 모달 창 제어 기능
<div 
   className={`${sub.modal} ${showModal ? '' : 'hidden'}`} 
   onClick={(e) => e.stopPropagation()}
>


```

- 시즌 선택: 모달 창에서 원하는 시즌을 선택하면 해당 시즌의 에피소드 목록이 보여집니다.
- 에피소드 정렬: "첫화부터" 버튼과 "최신화부터" 버튼을 통해 에피소드 목록의 정렬 순서를 바꿀 수 있습니다.
- 연속재생: 연속재생 스위치를 켜면 에피소드가 자동으로 연속해서 재생됩니다.
- 모달 창 제어: 모달 창은 사용자의 인터랙션에 따라 열리거나 닫힙니다.
- VideoPlayer 컴포넌트는 주어진 record 데이터를 이용해 비디오 플레이어 영역을 구성하며, 사용자와의 인터랙션에 따라 동적으로 변화하는 여러 가지 기능들을 제공합니다.

![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/128280528/12075cf2-8225-4d9a-bc38-5b29130567ff)

