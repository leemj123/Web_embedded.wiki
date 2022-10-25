## Node-red Dashboard로 데이터를 시각자료로 받아보자!
*** 
> 지난 주차에서 설정해줬던 Node-Red에서 이어보겠습니다.

### 대시보드 설치
> 
> **Node-Red에 대시보드를 설치해 봅시다.**
> 
> **팔렛트관리 탭에서 **
> 
> <img width="180" alt="30" src="https://user-images.githubusercontent.com/100738591/197416772-3b74ee22-5826-4c33-bebe-c8ea89e7bf86.PNG">
> 
> **설치가능한노드 탭에서 dashboard 검색합니다.**
> 
> `dashboard-evi 설치`
> 
> <img width="500" alt="31" src="https://user-images.githubusercontent.com/100738591/197416880-81b04845-e6bf-4207-a59f-d22427a3277c.PNG">
> 
> **좌측 탭에서 gauge 노드를 꺼내서 라즈베리파이에 연결해줍니다.**
> **계기판 형식으로 시각적 자료를 구현해줍니다.**
> 
> <img width="476" alt="32" src="https://user-images.githubusercontent.com/100738591/197417094-14b67afb-3ad4-4bf5-91c4-491c85bf919a.PNG">
> 
### 온도 대시보드 세팅
> 
> **이제 guage 노드를 세팅해봅시다**
> 
> 
> **대시보드 그룹지정**
> `dashboard 메뉴 선택, +tab 클릭, +group 클릭`
> 
> <img width="211" alt="33" src="https://user-images.githubusercontent.com/100738591/197417375-4013ef39-87c0-4cbe-a1ea-17ef2f1d2fdd.PNG">
> 
> **guage노드를 클릭합니다. 온도 부분부터 설정하겠습니다.**
> 
> <img width="433" alt="34" src="https://user-images.githubusercontent.com/100738591/197417464-24ce8418-2893-42ff-abcb-a7af77d480d5.PNG">
> 

### 습도 부분 설정하기
> 
> **습도를 표시하기위해 function노드를 추가해줍니다.**
> 
> **진행상황!**
>
> <img width="553" alt="35" src="https://user-images.githubusercontent.com/100738591/197417718-571ffea2-913a-4956-ba24-24fb0f8791fd.PNG">
> 
> **function노드를 설정합니다.**
> 
> `msg.payload = msg.humidity;` 
> **명령어로 습도 데이터를 받아오도록 합니다**
> 
> ![image](https://user-images.githubusercontent.com/100738591/197418054-31e6ee15-b428-497f-bf88-e09b032e0d0c.png)
> 
> **습도 guage 설정 부분입니다.**
> 
> <img width="406" alt="36" src="https://user-images.githubusercontent.com/100738591/197417951-b933b975-59db-478e-ada5-6034444e2d99.PNG">
> 
> **function 노드와 dht11도 연결 시켜주면 완성입니다.**
### Test
> **성공적으로 연결되었는지 테스트 해볼까요?**
>
> **dashboard 부분의 바로가기처럼 생긴 부분을 눌러주면 됩니다.**
> 
> <img width="189" alt="37" src="https://user-images.githubusercontent.com/100738591/197418201-8a641735-bc3a-4774-adec-2cbf9698d017.PNG">
> 
> **배포하기를 누르면 게이지가 움직이는 것을 볼 수 있습니다!**
>
> <img width="357" alt="38" src="https://user-images.githubusercontent.com/100738591/197418248-b5ba9e89-2c7b-4de9-88c9-4909dee1074f.PNG">
>
*** 
## DB연결하기 With MariaDB
*** 
### Raspberrypi에 MariaDB를 설치하여 데이터를 저장해봅시다.
> 
> `sudo apt-get install mariadb-server` **입력하여 DB를 설치합니다**
> 
> <img width="334" alt="100" src="https://user-images.githubusercontent.com/100738591/197667150-21d82d70-7b4d-4dc0-91b4-e40b0d35873c.PNG">
> 
> **Y를 눌러서 계속 설치합니다.**
> 
> <img width="346" alt="100" src="https://user-images.githubusercontent.com/100738591/197667413-10afaadc-c68f-470b-baeb-1aaabc97f7b9.PNG">
> 
### MariaDB 설정, 권한부여
> 
> `sudo service mysql start`
> 위의 명령어로 DB를 실행시켜줍니다.
> 이제 접속해봅시다
> 
> `sudo mysql -u root -p`
> root 계정으로 접속하려합니다. 비밀번호는 설정해주지 않았기에 공백에 엔터를 눌러 들어가줍니다.
> 
> <img width="373" alt="100" src="https://user-images.githubusercontent.com/100738591/197668467-dd362a37-8ca3-4865-8000-f564a3c344eb.PNG">
> 
> 
> `set password for 'root'@'localhost'=password('[비밀번호]');`
> 명령어를 입력하여 비밀번호를 설정해줍니다.
> 
> <img width="317" alt="100" src="https://user-images.githubusercontent.com/100738591/197668887-e1a4d4ca-3ed2-4410-abeb-16eec63e117d.PNG">
> 
> 
> root는 관리자 계정임으로 다른 계정을 하나 만들어주겠습니다.
> `CREATE user '계정명'@'%' IDENTIFIED BY '[패스워드]'`
> 
> <img width="300" alt="70" src="https://user-images.githubusercontent.com/100738591/197670006-406cbb01-eedb-4f1c-bdaf-3662462d3765.PNG">
> 
> 
> 새로운 DB 만들어줍니다.
> CREATE DATABASE '만들어줄 DB이름' CHARACTER SET utf8 collate utf8_general_ci;
> 
> <img width="352" alt="70" src="https://user-images.githubusercontent.com/100738591/197670513-b2d037b6-aad9-423e-bf89-02e63a3fabb0.PNG">
>
> 만들어준 계정이 권한을 부여해서 만든 DB에 접속할 수 있도록 설정합니다.
> * `grant all privileges on DB명.* to '계정명'@'%';` -> 계정이 DB의 모든 테이블에 접근가능 권한 부여
> * `grant all privileges on *.* to 계정명@'%' identified by '[비밀번호]';` -> pi 계정으로 다른 어플로 접근 할때 패스워드를 통해 접근할 수 있도록 해줍니다
> * flush privileges; -> 위의 명령어들을 활성화 시켜줍니다.
> 
> <img width="350" alt="46" src="https://user-images.githubusercontent.com/100738591/197672157-09f6f023-4629-4efa-baad-c2c50a5ef1d9.PNG">
> 
*** 
### 생성한 계정으로 DB에 접속해봅니다.
*** 
> ctrl+z 로 디렉토리를 처음으로 돌려줍니다.
> `mysql -u 계정명 -p` -> 만들어준 계정으로 접속합니다.





