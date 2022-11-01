# Smart Flowerpot
### 개요
  식물도 원하는게 전부 다르다. 종류에 따라서 식물에게 최적화된 온도와 습도는 천차 만별이다.
### 시스템 설계도
***
**구성품**
* 식물과 화분
* Raspberry-pi 4
* 온도센서 [DHT11]
* Usb 발열패드
* 토양수분센서 [YL69]
* Led 적색등 


**구상도**

<img width="295" alt="기말 구상도" src="https://user-images.githubusercontent.com/100738591/199339763-4c4601d1-47ff-41b4-8db4-919b587807e0.PNG">


**기술 설계도**
* YL69로 토양의 수분을 습도%로 나타내어 3시간마다 DB에 저장
* 지정 습도(식물마다 상이) 미만시 LED 상태 등 켜짐
* DHT11로 식물 주변의 온도 감지하여 3시간마다 DB에 저장
* 10'C 미만시 usb발열포트 켜짐



![기말 구상도2](https://user-images.githubusercontent.com/100738591/199344342-e083204f-4a9d-4e25-8dfc-7ed13f465ffa.PNG)


