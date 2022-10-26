## DB연결하기 With MariaDB
*** 
### Raspberrypi에 MariaDB를 설치하여 데이터를 저장해봅시다.
> 
> `sudo apt-get install mariadb-server` **입력하여 DB를 설치합니다**
> 
> <img width="400" alt="100" src="https://user-images.githubusercontent.com/100738591/197667150-21d82d70-7b4d-4dc0-91b4-e40b0d35873c.PNG">
> 
> **Y를 눌러서 계속 설치합니다.**
> 
> <img width="400" alt="100" src="https://user-images.githubusercontent.com/100738591/197667413-10afaadc-c68f-470b-baeb-1aaabc97f7b9.PNG">
> 
*** 
### MariaDB 설정, 권한부여
*** 
> 
> `sudo service mysql start`
> 
> 위의 명령어로 DB를 실행시켜줍니다.
> 이제 접속해봅시다
> 
> root 계정으로 접속하려합니다. 
> 비밀번호는 설정해주지 않았기에 공백에 엔터를 눌러 들어가줍니다.
> 
> `sudo mysql -u root -p`
> 
> <img width="400" alt="100" src="https://user-images.githubusercontent.com/100738591/197668467-dd362a37-8ca3-4865-8000-f564a3c344eb.PNG">
> 
> 
> 명령어를 입력하여 비밀번호를 설정해줍니다.
> 
> `set password for 'root'@'localhost'=password('[비밀번호]');`
> 
> <img width="400" alt="300" src="https://user-images.githubusercontent.com/100738591/197668887-e1a4d4ca-3ed2-4410-abeb-16eec63e117d.PNG">
> 
> 
> root는 관리자 계정임으로 다른 계정을 하나 만들어주겠습니다.
> 
> `CREATE user '계정명'@'%' IDENTIFIED BY '[패스워드]'`
> 
> <img width="400" alt="300" src="https://user-images.githubusercontent.com/100738591/197670006-406cbb01-eedb-4f1c-bdaf-3662462d3765.PNG">
> 
> 
> 새로운 DB 만들어줍니다.
> 
> `CREATE DATABASE '만들어줄 DB이름' CHARACTER SET utf8 collate utf8_general_ci;`
> 
> <img width="400" alt="300" src="https://user-images.githubusercontent.com/100738591/197670513-b2d037b6-aad9-423e-bf89-02e63a3fabb0.PNG">
>
> 만들어 준 계정에 권한을 부여해서 만든 DB에 접속할 수 있도록 설정합니다.
> * `grant all privileges on DB명.* to '계정명'@'%';` 
> 
> -> 계정이 DB의 모든 테이블에 접근가능 권한 부여
> 
> * `grant all privileges on *.* to 계정명@'%' identified by '[비밀번호]';` 
> 
> -> pi 계정으로 다른 어플로 접근 할때 패스워드를 통해 접근할 수 있도록 해줍니다
> 
> * `flush privileges;`
> 
> -> 위의 명령어들을 활성화 시켜줍니다.
> 
> <img width="400" alt="300" src="https://user-images.githubusercontent.com/100738591/197672157-09f6f023-4629-4efa-baad-c2c50a5ef1d9.PNG">
> 
*** 
### 생성한 계정으로 DB에 접속해봅니다.
*** 
> ctrl+z 로 디렉토리를 처음으로 돌려줍니다.
> 
> `mysql -u 계정명 -p` -> 비밀번호 입력 후 만들어준 계정으로 접속합니다.
> 
> <img width="400" alt="47" src="https://user-images.githubusercontent.com/100738591/197734572-5cc5e9c5-8241-4481-a034-5dc0a0193742.PNG">
> 
> 위에서 유저와 DB를 연결 시켜 줬었습니다. 확인해볼까요?
> 
> `show databases`
> 
> <img width="300" alt="100" src="https://user-images.githubusercontent.com/100738591/197736838-2832e84c-e6ff-410d-af4b-df1f008c8095.PNG">
> 
> dht11이 잘 연결되어있네요!
*** 
### SQL쿼리문을 사용해서 DB를 세팅해봅시다.
*** 
> dht11 데이터베이스를 지정합니다.
> 
> <img width="400" alt="200" src="https://user-images.githubusercontent.com/100738591/197737908-dccde4f2-839d-44ab-adeb-d4bbed5d582e.PNG">
> 
> 이제 라즈베리파이의 dht11에서 정보를 받아올 구획을 정의해줘야 합니다.
> 
> `CREATE TABLE [테이블 이름](센서 varchar(30), 수집시간 datetime, 온도_c float, 온도_f float, 습도 float);`
> 
> 온도_c는 섭씨, 온도_f는 화씨 데이터를 받을 부분입니다.
> 
> 테이블이 만들어졌는지 확인해봅시다.
> 
> `show tables`
> 
> <img width="467" alt="200" src="https://user-images.githubusercontent.com/100738591/197740598-0bd09bc2-a7b9-4a7c-8b81-b5e472dfad1b.PNG">
> 
> 테이블의 Colum들은 `describe dht11_data;` 로 볼 수 있습니다.
> 
> <img width="418" alt="51" src="https://user-images.githubusercontent.com/100738591/197741235-61609c3a-c0a5-407d-91b9-50b3be5f9e45.PNG">
> 
> 이제 데이터를 담을 일만 남았습니다!
> exit로 디비 종료 후 node-red로 접속해 줍니다.
> 
***
### 데이터 받기
*** 
> 전 시간에 TimeStamp의 반복 출력을 1초로 해놨었습니다. 5초로 바꿔서 받아봅시다.
> 
> <img width="662" alt="52" src="https://user-images.githubusercontent.com/100738591/197742499-72f5cd03-644f-41cb-8ab0-c07120d2c241.PNG">
> 
> 팔렛트 관리에서 
> 
> <img width="250" alt="30" src="https://user-images.githubusercontent.com/100738591/197743118-dab18e3f-abe0-4b27-bf81-561cb22991bd.PNG">
> 
> mysql을 사용하기 위해서 노드를 받아줍니다.
> 
> <img width="550" alt="53" src="https://user-images.githubusercontent.com/100738591/197743312-a9cfeddc-3cb7-4d29-86ab-41d67ecd360c.PNG">
> 
> 노드를 찾아서 끌고 와줍니다.
> 
> <img width="697" alt="54" src="https://user-images.githubusercontent.com/100738591/197743922-506b015b-3ff8-41f3-a233-cd951fc3192c.PNG">
> 
> mysql 노드를 더블클릭하여 세팅해봅시다.
> 
> <img width="400" alt="55" src="https://user-images.githubusercontent.com/100738591/197744017-0270ab7b-1063-4704-b24f-0a0b66448c9e.PNG">
> 
> 만들었던 유저 id, 유저 비밀번호, 연결하고싶은 디비이름 순으로 적어줍니다.
> 
> <img width="401" alt="56" src="https://user-images.githubusercontent.com/100738591/197749565-1355c02d-0155-4f98-899b-ec45ced6f495.PNG">
> 
> dht11의 데이터를 DB에 넣기위해 형식을 맞춰줘야 합니다. 
> function 노드를 꺼내와 형식변환 기능을 갖춰줍니다.
> 
> <img width="355" alt="57" src="https://user-images.githubusercontent.com/100738591/197749938-c699428c-d0bc-4d51-92c1-8fb897f013bf.PNG">
>
> function을 수정해줍니다.
> 
> <img width="463" alt="58" src="https://user-images.githubusercontent.com/100738591/197750071-ee2207b9-9f51-4b21-9a09-a31527d48ebe.PNG">
>
> 해당 코드입니다.
> 
>     var sensor = "'" + msg.topic + "'";
> 
>     var timezoneOffset = new Date().getTimezoneOffset() * 60000;
>     var timezoneDate = new Date(Date.now() - timezoneOffset);
> 
>     var time = timezoneDate.toISOString().slice(0, 19).replace('T', ' ');
>     var temp_c = msg.payload;
>     var temp_f = temp_c * (9 / 5) + 32;
>     var humid = msg.humidity;
>     
>     msg.topic = "INSERT INTO dht11_data (\`센서\`,\`온도_c\`,\`온도_f\`,\`습도\`,\`수집시간\`)"; // db colum 형식
>     msg.topic = msg.topic + "VALUES(" + sensor + ",\'" + temp_c + "\'" + ",\'" + temp_f + "\'" + ",\'" + humid + "\'" + ",\'" + time + "\'" + ")";
>     return msg; 
> 
*** 
### 최종 확인
***
> 최종 모식도입니다.
> 
> <img width="545" alt="59" src="https://user-images.githubusercontent.com/100738591/197751459-434da8c5-10ba-4dce-af51-d9aa0a12ecbc.PNG">
> 
> DB에 잘 저장되었는지 확인해봅시다.
> * MariaDB에 연결 -> `mysql -u [user] -p`
> * 유저의 DB에 연결 -> `use [DB이름]`
> * DB의 보고싶은 Table을 조회 -> `select * from [table 이름];`
> 
> <img width="454" alt="60" src="https://user-images.githubusercontent.com/100738591/197752483-e4aa9b70-fc57-4063-9d6c-ee785a2daa21.PNG">
> 
> * 성공!
