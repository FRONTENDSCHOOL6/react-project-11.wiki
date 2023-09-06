# 1. Pocketbase에서 각자 작업한 파일을 Pocketbase로 합쳐서 올리기
## 문제 상황

1. Pockethost에서 공동 작업한 collection과 field를 개인 Pocketbase로 가져가 data를 생성
2. data 작업 완료 후 filezila를 이용해 데이터를 옮기면 데이터는 정상적으로 이동했으나 pockethost 레코드에 출력이 되지 않음
<img width="814" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/c73ee735-3c50-4fe5-af1b-4109d372149d">
storage에는 데이터가 정상적으로 이동한 모습
3. table 정보를 담고있는 data.db가 추가가 아닌 덮어써지는 문제가 발생하면서 기존에 있던 table 정보가 사라짐
<img width="829" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/2d31665c-ede9-4adf-87d1-131bd7160d8e">


## 문제 해결
1. 데이터를 덮어쓰는 것이 아닌 추가를 해야하기 때문에 data.db 파일을 열어야함.
  1.1 [SQLite](https://sqlitebrowser.org/dl/)에서 환경에 맞는 viewer 다운로드 후 
2. 추가해야할 data.db 열기
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/37506514-fa88-42c8-90f7-e48e58a25d76)
table 내용 복사 후
3. 기존 data.db 파일에 붙여넣기
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/3d721851-49f2-41d3-a28a-d05485855194)
4. data.db와 데이터 filezila를 이용해 전송하기
![image](https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/52d1f8d9-4887-4861-8b35-e52f061942cd)






