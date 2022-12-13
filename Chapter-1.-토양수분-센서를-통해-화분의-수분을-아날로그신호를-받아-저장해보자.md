# 개인프로젝트 : Smart FLowerpot

*** 
## 토양 수분 센서와 Raspberry pi 연결하기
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
> 회로도 추가 사진입니다.
> 
> ![as](https://user-images.githubusercontent.com/100738591/206678894-6ff3c209-c2ce-4e66-84d2-318e8dd73291.png)
> 
> 이제 잘 작동시킬 코드를 만들어줄 차례입니다!
> 라즈베리파이에 새로운 .py 확장자 파일을 만들어줍니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/206683129-deed053d-fb07-4a93-b2f1-54db12e8c755.png)
> 
> 
> 실행소스를 넣어줍니다.
> 
<pre>
<code>
#실행소스코드
import RPi.GPIO as GPIO
import time
import spidev

GPIO.setmode(GPIO.BCM)
DIGIT=23
GPIO.setup(DIGIT, GPIO.IN)
spi=spidev.SpiDev()
spi.open(0,0)
spi.max_speed_ hz=500000

#ADC로 변환된 값을 가져오는 함수
def read_spi_adc(adcChannel):
   adcValue=0
   buff =spi.xfer2([1, (8+ adechannel)<<4,0])
   adcValue = ((bum[1]&3)<<8)+buff[2]
   return adcValue
try:
  while True:
    adcValue=read_spi_adc(0)
    print("토양수분: %d" %(adcValue))
    digit_val=GPIO.input(DIGIT)
    print("Digit Value : %d"%(digit_val))
    time.sleep(1)
finally:
  GPIO.cleanup()
  spi.close()
</code>
</pre>
> 
> 🔴 spidev를 제대로 인식하지 못해 오류가 발생할 수 있습니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/206684754-5fea7cfb-ea4c-4b29-a47c-ad23379d9ffe.png)
> 
> **오류해결**
> spidev 라이브러리를 사용하기 위해 설치확인 & 설정이 필요합니다.
> 
> 설치 확인 명령어 ⏩ `pip3 show spidev`
> 
> 설치 명령어 ⏩ `sudo pip3 install --upgrade spidev`
> 
> 설치 완료되어 했다면 ⏩ `sudo raspi-config`
> 
> 3번 interface Options에서 
> 
> ![image](https://user-images.githubusercontent.com/100738591/206685987-9e8d589e-3a15-4fcb-8df8-95c8527283c3.png)
> 
> SPI ⏩ Yes 를 통해 Enable로 바꿔줍니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/206686304-6f698b9d-52f6-4ef5-b976-1134d237794f.png)
> 
***
> 데이터가 정상 출력됩니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/207326920-d295d955-2e44-4f52-aaea-677b6f715aba.png)



