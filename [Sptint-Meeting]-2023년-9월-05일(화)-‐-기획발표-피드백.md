## 🪴 기획 발표 피드백

- 포켓베이스 : 제공된 공식 문서 보기
- erd : 각 데이터 끼리의 관계도 작성하기
    - 참고 자료
    
        - [데이터 모델링 (feat. ERD)](https://velog.io/@mon99745/%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81-feat.-ERD)
    
        - [📋 데이터 모델링 개념 & ERD 다이어그램 작성 💯 총정리](https://inpa.tistory.com/entry/DB-%F0%9F%93%9A-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81-1N-%EA%B4%80%EA%B3%84-%F0%9F%93%88-ERD-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8)

<br>
  
## 🪴 ERD 작성하기

- 작업 페이지 ([링크](https://app.diagrams.net/#G1DDkYGZQnJotee6cLi48OYVfC_S6gxoIu))

![TAING drawio](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/f470119c-5b3b-4ffe-897e-8cea30efa10b)

<br>

## 🪴 데이터 베이스 구성 - 파트 나누기

TV 프로그램의 장르 5개씩 각자 맡아서 데이터 구성 작업하기

장르별 10개씩 데이터 추가하기

- admin, tvTag 작업된 pocketbase 폴더 다운받아 작업 환경 동기화
    - Mac ver. : [[pocketbase_mac.zip](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/b77d51f0-85d1-4c5b-a81d-8f3ad22581f0/pocketbase_mac.zip)]
        
    - Window ver. : [[pocketbase win.zip](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/6a4ed618-39a2-4650-a6ad-b77deac878e8/pocketbase_win.zip)]

- 담당 장르 및 admin 계정 배분
    - 유동균 : 공포, 리얼리티, 토크쇼, 교양, 다큐멘터리, 키즈
    - 강수현 : 스포츠, 음악, 사극(시대극), 공연, 디지털 오리지널
    - 김다인 : 드라마, 예능, 해외시리즈, 애니메이션, 로맨스, 코미디  
    - 이송엽 : 스릴러, 미스터리, 모험, 액션, 판타지, 무협
        
<br>

## 🪴 반응형 구현 여부

- 웹뷰만 구현 vs 모바일 뷰까지 구현
    - 현재 티빙 사이트는 웹뷰 서비스만 제공하고 있음
    - 모바일로 접속 시 아래 화면이 뜨면서 모바일 브라우저로는 서비스 이용 불가
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/c0d33e9c-26d3-40eb-a830-221249a4bf74)

    - 모바일 뷰를 구현한다면 모바일 뷰 디자인 작업을 해야하므로, 디자인 작업보단 기능 구현에 집중하고자 기존 시안을 선택한 의미가 퇴색하게 됨.
    

>  웹뷰만 구현

모바일로 접속시 실제 TIVING 처럼 모바일 APP 이용 안내 화면으로 보내기.

![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/c0d33e9c-26d3-40eb-a830-221249a4bf74)
    
![Untitled](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/105577805/1b0dc25f-7a11-4bdb-9c42-4993c02ddb48)

<br>

## 🪴 다음 안건

- 각자 구성한 데이터 베이스 합치기