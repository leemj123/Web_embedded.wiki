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
> 코드 전체 입니다. 추가된 부분은 주석으로 표시되었습니다.
> 
<pre>
<code>
#실행소스코드
import RPi.GPIO as GPIO
import time
import spidev

#--------추가 -------
GPIO.setwarnings(False)
---------------------
GPIO.setmode(GPIO.BCM)
DIGIT=23
GPIO.setup(DIGIT, GPIO.IN)
#--------추가 -------
GPIO.setup(DIGIT, GPIO.OUT)
---------------------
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
    #YL69 Control---------------------
    adcValue=read_spi_adc(0)
    print("토양수분: %d" %(adcValue))
    digit_val=GPIO.input(DIGIT)
    print("Digit Value : %d"%(digit_val))
    time.sleep(1)
#--------추가 ------- 켜졌다 꺼지도록
    #LED Control-----------------------
    if adcValue > 800: 수분이 적으면 (최대 1024)
        GPIO.output(23,False) # ON
        time.sleep(2)
    else :
        GPIO.output(23,True) # OFF
        time.sleep(2)
---------------------
finally:
  GPIO.cleanup()
  spi.close()
</code>
</pre>
> 
> 성공!
> 
> ![image](https://user-images.githubusercontent.com/100738591/207339759-99050693-49f3-4f27-97d3-acaf8f26ab1e.png)






