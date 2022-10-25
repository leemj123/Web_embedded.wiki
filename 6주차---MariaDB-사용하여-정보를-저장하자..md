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
> 
> 위의 명령어로 DB를 실행시켜줍니다.
> 이제 접속해봅시다
> 
> root 계정으로 접속하려합니다. 비밀번호는 설정해주지 않았기에 공백에 엔터를 눌러 들어가줍니다.
> `sudo mysql -u root -p`
> 
> <img width="373" alt="100" src="https://user-images.githubusercontent.com/100738591/197668467-dd362a37-8ca3-4865-8000-f564a3c344eb.PNG">
> 
> 
> 명령어를 입력하여 비밀번호를 설정해줍니다.
> 
> `set password for 'root'@'localhost'=password('[비밀번호]');`
> 
> <img width="317" alt="100" src="https://user-images.githubusercontent.com/100738591/197668887-e1a4d4ca-3ed2-4410-abeb-16eec63e117d.PNG">
> 
> 
> root는 관리자 계정임으로 다른 계정을 하나 만들어주겠습니다.
> 
> `CREATE user '계정명'@'%' IDENTIFIED BY '[패스워드]'`
> 
> <img width="300" alt="70" src="https://user-images.githubusercontent.com/100738591/197670006-406cbb01-eedb-4f1c-bdaf-3662462d3765.PNG">
> 
> 
> 새로운 DB 만들어줍니다.
> `CREATE DATABASE '만들어줄 DB이름' CHARACTER SET utf8 collate utf8_general_ci;`
> 
> <img width="352" alt="70" src="https://user-images.githubusercontent.com/100738591/197670513-b2d037b6-aad9-423e-bf89-02e63a3fabb0.PNG">
>
> 만들어준 계정이 권한을 부여해서 만든 DB에 접속할 수 있도록 설정합니다.
> * `grant all privileges on DB명.* to '계정명'@'%';` 
> -> 계정이 DB의 모든 테이블에 접근가능 권한 부여
> * `grant all privileges on *.* to 계정명@'%' identified by '[비밀번호]';` 
> -> pi 계정으로 다른 어플로 접근 할때 패스워드를 통해 접근할 수 있도록 해줍니다
> * `flush privileges;`
> -> 위의 명령어들을 활성화 시켜줍니다.
> 
> <img width="350" alt="46" src="https://user-images.githubusercontent.com/100738591/197672157-09f6f023-4629-4efa-baad-c2c50a5ef1d9.PNG">
> 
*** 
### 생성한 계정으로 DB에 접속해봅니다.
*** 
> ctrl+z 로 디렉토리를 처음으로 돌려줍니다.
> `mysql -u 계정명 -p` -> 만들어준 계정으로 접속합니다.