# 개인프로젝트 : Smart FLowerpot
## 1주차

### 사용 부품
> * 부품 목록은 아래와 같습니다.
>  
> <img width="357" alt="1-2" src="https://user-images.githubusercontent.com/100738591/204546948-55e8661c-164f-449e-9d0e-879f36693660.PNG">
> 
*** 
### 토양 수분 센서와 Raspberry pi 연결하기
>
> * YL-69 특성
> 
> <img width="300" alt="1-3" src="https://user-images.githubusercontent.com/100738591/204548350-d82faf22-15e3-4b6b-abba-cb84e10c5e57.PNG">
> 
> > VCC : 3.3V ~ 5V 사이에 전압 연결
> > 
> > GND : GND 연결
> > 
> > DO : 수분의 양의 따라 1,0 두가지 값을 출력하며 가변저항을 이용해여 감도를 조절할 수 있습니다.
> > 
> > AO : 0 ~ 1023 값을 출력하며 수분이 없을때 1023, 수분이 최대일때 0으로 수분의 양에 따라 값이 줄어듭니다.
> > 
> >      이때 출력값은 아날로그 값 임으로 Analog-Digital Converter를 사용해 디지털로 변환하여야 라즈베리파이가 인식할 수 있습니다.
> 
> * 아래 회로도를 따라 연결합니다.
> 
> <img width="500" alt="1-1" src="https://user-images.githubusercontent.com/100738591/204543403-f0ab1b4d-58d5-4510-a331-c6e113e223ac.PNG">
> 
> 실행소스는 맨아래의 코드를 적용합니다
> 
> 