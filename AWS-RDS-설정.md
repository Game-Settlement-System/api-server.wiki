![AWS RDS 검색](https://user-images.githubusercontent.com/105027508/177070936-932c3cfa-59d6-4684-a583-848717054786.png)
# aws 페이지에서 rds 검색

![AWS 데이터베이스 생성 클릭](https://user-images.githubusercontent.com/105027508/177070887-488a8af2-bcf6-4c5a-8544-6141ed146788.png)
# 데이터 베이스 생성 클릭

![db 버전 설정](https://user-images.githubusercontent.com/105027508/177071381-fe0943f6-2584-4096-a62b-aefed77cd251.png)
사용할 db서버 클릭

![프리티어 설정 DB 인스턴스](https://user-images.githubusercontent.com/105027508/177071125-7610ca8d-1822-4d91-b8d4-638203055442.png)

무료 사용시 프리티어 클릭

DB인스턴스 식별자에 생성할 DB인스턴스 입력

![db master 계정](https://user-images.githubusercontent.com/105027508/177071244-45967973-6cb6-4a0f-b1ab-4e039193fea9.png)

master 계정 설정 기본 계정 postgres
master 계정 비밀번호 입력
![rds 스토리지 설정](https://user-images.githubusercontent.com/105027508/177071658-5b6da039-c0ab-4053-b7fc-105788621def.png)
프리티어 사용시 스토리지 자동 조정 활성화 해제 필요(20GB 넘어가면 자동으로 스토리지 용량 추가로 비용 청구 됌)
![증rds 암호인](https://user-images.githubusercontent.com/105027508/177071807-2314a910-f453-43ce-8e2f-109e705292bc.png)
데이터베이스 인증 암호 인증 선택 후 데이터 베이스 생성 몇분 소요 될 수 있습니다.



# AWS RDS 생성 후 설정 query tool(dbever) 연결
![rds db선택](https://user-images.githubusercontent.com/105027508/177072197-a3799164-1f8d-4948-b81a-880352e6bae5.png)
데이터 베이스에서 db 식별자 중 사용할 데이터 베이스URL 클릭

![연결보안 선택](https://user-images.githubusercontent.com/105027508/177072349-acdfb651-8129-4ee4-9091-970574ebe299.png)
연결&보안의 VPC 보안 그룹의 default 클릭
![인바운드 큐칙 편집](https://user-images.githubusercontent.com/105027508/177072631-ebd3d937-c4f3-4951-b454-b02a2bec656e.png)

인바운드 규칙 편집
![규칙 추가](https://user-images.githubusercontent.com/105027508/177072709-43442065-93ad-44aa-8dbe-f13086cedb09.png)

규칙 추가 클릭 후 추가된 보안 그룹 규칙 ID에 사용자 지정 옆의 돋보기 버튼 클릭시 0.0.0.0/0으로 설정 후 규칙 저장

## dbeaver 설치 및 postgresql 설정법
https://wylee-developer.tistory.com/39

서버 접근시 필요 정보는 slack에 공유 하겠습니다.
