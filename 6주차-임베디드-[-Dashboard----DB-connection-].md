## DB연결하기 With MariaDB
*** 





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





