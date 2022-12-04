# Smart Flowerpot
### 개요
  식물 종류마다 원하는 온도와 물을 줘야하는 시기가 전부 다르기에 종류에 따라 달리 식물에게 최적화된 온도와 습도를 제공해야 한다. 이를 위해 식물에게 사용자가 정의한 온,습도를 항시 제공할 수 있도록 계획.
### 시스템 설계도
***
**구성품**
* 식물과 화분
* Raspberry-pi 4
<img width="357" alt="1-2" src="https://user-images.githubusercontent.com/100738591/204546948-55e8661c-164f-449e-9d0e-879f36693660.PNG">


* USB 카메라


**구상도**

<img width="600" alt="기말 구상도" src="https://user-images.githubusercontent.com/100738591/202093862-f11cbcc5-b306-4672-8480-fbe0d2c69833.PNG">



**기술 설계도**
* YL69로 토양의 수분을 습도%로 나타내어 3시간마다 DB에 저장
* 지정 습도(식물마다 상이) 미만시 LED 상태 등 켜짐
* DHT11로 식물 주변의 온도 감지하여 3시간마다 DB에 저장
* 10'C 미만시 usb발열포트 켜짐


<img width="600" alt="기말 구상도 2" src="https://user-images.githubusercontent.com/100738591/201885615-28f6194d-4537-4bd1-8ff4-5e697159fba6.PNG">


