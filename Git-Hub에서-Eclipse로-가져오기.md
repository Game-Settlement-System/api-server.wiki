### 1. Help - Eclipse Marketplace
 
![1](https://user-images.githubusercontent.com/64649600/177440519-8569bfa6-f3a0-43d6-bce6-d98190ab4839.png)

### 2. Find에 spring 검색해서 Spring Tools 3 .... install

![2](https://user-images.githubusercontent.com/64649600/177440615-fbca16a6-a17a-4ca4-996d-d3c17ef9fda9.png)

### 3. 그대로 confirm 해준다

![3](https://user-images.githubusercontent.com/64649600/177440670-28eb77c3-9122-4f38-92c8-3262fb4b20e9.png)
 
### 4. 다 끝나면 I accept the... 체크 해주고 Finish, 끝나면 Eclipse가 재시작 할수도 있다

![4](https://user-images.githubusercontent.com/64649600/177440703-b0d1ceff-b7bc-4135-b441-e335aac109e5.png)

### 5. window - Show View - Other

![5](https://user-images.githubusercontent.com/64649600/177440770-d50aac4e-004f-4ef1-a657-66956fed9c66.png)

### 6. git 검색 후 Git Repositories 찾아서 open

![6](https://user-images.githubusercontent.com/64649600/177440877-e5492293-3134-4cc3-b36c-717b21552987.png)

### 7. 화면 좌측에 Git Repositories가 열리면 아래 보이는 버튼을 눌러준다

![7](https://user-images.githubusercontent.com/64649600/177440936-39a54d68-cd29-4cae-aa62-831aac80f019.png)

### 8. 그러면 아래와 같은 화면이 뜨는데 URI에 Git hub 링크를 복사해준다 (링크가 올바르면 Host와 Repository path가 자동으로 채워진다)

![8](https://user-images.githubusercontent.com/64649600/177440982-acb35f91-651f-44bf-8bfe-fc9c1e7b3972.png)

### 9. 계속 next 해준다 

![9](https://user-images.githubusercontent.com/64649600/177441223-b34b5393-d9d2-46db-a6db-b33a34bae525.png)

### 10. 경로 지정 잘 하고 Finish

![10](https://user-images.githubusercontent.com/64649600/177441285-25e830d7-3966-4d91-a59e-dc0d3de5b5f9.png)

### 11. 그러면 Git Repository에 폴더 하나가 생긴 것을 볼 수 있다

![11](https://user-images.githubusercontent.com/64649600/177441313-5b81cc5c-250c-42d1-87cf-4865dbf15bd7.png)

### 12. 새로 생성된 폴더에 마우스 오른쪽 키를 눌러서 Import Project를 선택

![12](https://user-images.githubusercontent.com/64649600/177441362-4bf6e599-5aa0-4ca6-8d18-ef408256e43b.png)

### 13. 경로 지정 잘 해주고 Finish

![13](https://user-images.githubusercontent.com/64649600/177441447-c68b5560-6aba-439f-ab77-8d1c7038f476.png)

### 14. 그러면 Project Explorer에 project가 하나 생긴 것을 볼 수 있는데 아래와 같이 에러가 있다

![14](https://user-images.githubusercontent.com/64649600/177441501-d4bbdd9a-2a76-4550-89f2-3e9047baf9e9.png)

### 15. 프로젝트에 마우스 오른쪽 키를 눌러서 Configure - Add Gradle Nature

![15](https://user-images.githubusercontent.com/64649600/177441603-b49954f8-1f68-4788-8422-bf7cf792dc5a.png)

### 16. 이렇게 하면 에러가 없어진 것을 볼 수 있다

![16](https://user-images.githubusercontent.com/64649600/177441721-08f79d28-c7b7-4d1e-a5dd-12d7a5e56162.png)
 
### 17. 그리고 다시 마우스 오른쪽 키를 눌러서 Gradle - Refresh Gradle Project 를 한번 해준다

![17](https://user-images.githubusercontent.com/64649600/177441764-c28d303a-b7d0-41d0-ae3a-b824c77bec74.png)

### 18. window - Show View - Other

![18](https://user-images.githubusercontent.com/64649600/177441886-c9b6b9a3-643b-4bac-bc79-694e6bf3a58f.png)

### 19. boot 검색 후 Boot Dashboard가 있으면 open

![19](https://user-images.githubusercontent.com/64649600/177442025-d432ff3e-29a5-496f-89d8-6bd6979fce14.png)

### 20. 아래에 생긴 Boot Dashboard에서 local 아래에 있는 project 선택 후 실행

![20](https://user-images.githubusercontent.com/64649600/177442449-30927ca5-d02c-4018-9f8c-8c17ad8a3750.png)

### 21. 이렇게 하면 에러를 볼 수 있는데 이제 환경 변수를 추가해 줘야 한다

![21](https://user-images.githubusercontent.com/64649600/177442619-8024f4db-f5e2-4850-82c3-ee1f20bda5eb.png)

### 22. Run - Run Configurations

![22](https://user-images.githubusercontent.com/64649600/177442769-2a2fa47d-65d9-4ba0-8bb2-c9049edd3334.png)

### 23. Spring Boot App에 프로젝트 이름으로 시작된 아이콘이 하나 있는데 그걸 눌러주고 Environment를 찾아서 눌러준다

![23](https://user-images.githubusercontent.com/64649600/177442839-d0152aa9-e093-42c5-ab98-057fd5f415fd.png)

### 24. Add

![24](https://user-images.githubusercontent.com/64649600/177443588-a009f7bc-f205-4de2-a385-08f8a9edc64b.png)

### 25. 필요한 환경 변수들을 넣어주고 Apply - Run

![25](https://user-images.githubusercontent.com/64649600/177443675-9175a254-3848-4723-a2b7-0cf72d2865e1.png)

### 26. 다시 실행하고 Chrome에서 주소를 입력하고 들어서 실행 되는거 확인

![26](https://user-images.githubusercontent.com/64649600/177444500-1679d496-167f-4c4d-8e8f-befb43f17780.png)

