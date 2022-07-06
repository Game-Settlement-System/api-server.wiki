# Slack 명령어

## Slack & Github

### 권한부여
slack에 해당 채널에서 github관련 설정및 구가 관련하여 권한을 부여할수있습니다.

명령어
권한부여 설정 => /github subscribe [github ID]/[Repository 명]

권한부여 해제 => /github unsubscribe [github ID]/[Repository 명]


===========================================================================================================================


### 알림 사용자 지정

설정은 / 명령으로 시작(구성)됩니다.

Ex) 

활성화 => /github subscribe [github ID]/[Repository 명] [명령어]

비활성화 => /github unsubscribe [github ID]/[Repository 명] [명령어]

@[명령어]


------------ 기본적으로 slack에 활성화가 되어있음 -------------

issues = 공개 또는 종료된 문제

/github subscribe [github ID]/[Repository 명] issues

pulls = 신규 또는 병합된 풀 리퀘스트 및 "검토 준비 완료" 로 표시된 풀 리퀘스트 초안

/github subscribe [github ID]/[Repository 명] pulls

commits = 기본 브랜치에 대한 새로운 커밋(보통은 main)

/github subscribe [github ID]/[Repository 명] commits

releases = 출판된 릴리스

/github subscribe [github ID]/[Repository 명] releases

deployments = 배토 검토 알림 침 배포 상태 업데이트

/github subscribe [github ID]/[Repository 명] deployments

------------ 기본적으로 slack에 활성화가 안되어있음 -------------

reviews = 풀 리퀘스트 리뷰

/github subscribe [github ID]/[Repository 명] reviews

comments = 이슈와 풀 리퀘스트에 대한 새로운 코멘트

/github subscribe [github ID]/[Repository 명] comments

branches = 생성 또는 삭제된 분기

/github subscribe [github ID]/[Repository 명] branches

+label:"your label" = 레이블을 기반으로 문제, 풀 요청 및 댓글을 필터링

/github subscribe [github ID]/[Repository 명] +label:"your label"

discussions = 토론이 생성되거나 답변

/github subscribe [github ID]/[Repository 명] discussions


**commits 분기필터

commits:*  = 모든 브랜치에서 커밋 알림

commits:myBranch  = 특정 브랜치의 커밋 알림

commits:users/*  = 브랜치 패턴의 커밋 알림


===========================================================================================================================

#  Slack 기능

### 책갈피(고정)

![image](https://user-images.githubusercontent.com/106130768/177451306-04718040-9ef2-49d7-98cd-111fd7483d4e.png)


해당 채널 안에서 자주 이동하거나 중요한 url을 즐겨찾기처럼 저장해놓을수 있다

![image](https://user-images.githubusercontent.com/106130768/177451449-9df41fa1-b56f-40fc-acf1-8a6d5102c554.png)


책갈피 추가를 누르면 위와 같이 창이뜸. 이때 링크에 고정시켜 놓을 url링크를 입력후 아래 이름설정후 추가

![image](https://user-images.githubusercontent.com/106130768/177451672-14d978ba-f41c-4c59-ab06-6623551ed0f2.png)


책갈피 추가 완료!! (해당 책갈피 클릭시 링크로 이동됨!!)