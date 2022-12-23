## 개인프로젝트 : Smart Flowerpot
*** 
### 토양수분 센서 아날로그 값으로 LED 제어하기
> 아래의 회로도를 참고합니다. 
> 
> ![image](https://user-images.githubusercontent.com/100738591/208421088-8970aa6f-3216-44c3-a738-606463996f80.png)
> 
> GPIO 23 - 16번 핀으로 설정합니다. (GND는 YL69에서 가져왔기 때문에 설정 안해줘도 됩니다.)
> 
> 실제 회로도 입니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/207335732-5052ccfc-6760-4750-8025-742c19f89d50.png)
> ***  
> 만들었던 YL69 파일에 코드를 추가하겠습니다.
> 
> -
> 
> 코드 전체 입니다.
> 
<pre>
<code>
#실행소스코드

import RPi.GPIO as GPIO
import time
import spidev

import adafriut_dht
import board


GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

mydht = adafruit_dht.DHT11(board.D20)
DIGIT=23
GPIO.setup(DIGIT, GPIO.IN)
GPIO.setup(DIGIT, GPIO.OUT)

spi=spidev.SpiDev()
spi.open(0,0)
spi.max_speed_ hz=500000


def read_spi_adc(adcChannel):
   adcValue=0
   buff =spi.xfer2([1, (8+ adechannel)<<4,0])
   adcValue = ((bum[1]&3)<<8)+buff[2]
   return adcValue
try:
  while True:
    #YL69 Control---------------------
    adcValue=read_spi_adc(0)
    print("Soil: %d" %(adcValue))
    digit_val=GPIO.input(DIGIT)
    print("Digit Value : %d"%(digit_val))
    
    #dht11 Control--------------------
    temperature = dhtDevice.temperature
        print(
            "{:.1f} C   % ".format(temperature)
        )
    
    #LED Control-----------------------
    if adcValue > 800 || temperature < 10:
        GPIO.output(23,False) # ON
        time.sleep(2)
    else :
        GPIO.output(23,True) # OFF
        time.sleep(2)

finally:
  GPIO.cleanup()
  spi.close()
</code>
</pre>
> 
> 
> 성공!
> 
> ![image](https://user-images.githubusercontent.com/100738591/209301624-3c1b55c7-cb8b-4c6d-8406-63af3fd2a5e4.png)






