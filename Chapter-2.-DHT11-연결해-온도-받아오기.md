# 개인프로젝트 : Smart FLowerpot

*** 
##  DHT11 연결해 온도 받아오기
> 
> ![image](https://user-images.githubusercontent.com/100738591/208412603-1481db06-5a17-47b9-b201-181adba87402.png)
> 
> **DHT11**
> > VCC : 3.3V ~ 5V 사이에 전압 연결, 2 pin 연결
> > 
> > GND : 6 pin으로 연결
> > 
> > DATA : 38 pin으로 연결(GPIO)
> 
> * 아래 회로도를 따라 연결합니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208413004-b37245a7-a878-4e78-99d6-b33b5e69775e.png)
> 
> 
> 실 회로도 사진입니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/209303463-e3923043-d51d-43d0-b6f8-fc7da1aa9a94.png)
> 
 *** 
> 기존 파일에 코드를 추가해주겠습니다.
> 
<pre>
<code>
import RPi.GPIO as GPIO
import time
import spidev
#--------추가 -------
import adafruit_dht
import board
#--------------------

GPIO.setwarnings(False)
GPIO.setmode(GPIO.BCM)

#--------추가 -------
mydht = adafruit_dht.DHT11(board.D20)
#--------------------

DIGIT=23
GPIO.setup(DIGIT, GPIO.IN)
GPIO.setup(23,GPIO.OUT)
spi=spidev.SpiDev()
spi.open(0,0)
spi.max_speed_hz=500000


def read_spi_adc(adcChannel):
   adcValue=0
   buff =spi.xfer2([1,(8+adcChannel)<<4,0])
   adcValue = ((buff[1]&3)<<8)+buff[2]
   return adcValue

try:
  while True:
      #YL69 Control
    adcValue=read_spi_adc(0)
    print("토양수분: %d"%(adcValue))
    digit_val=GPIO.input(DIGIT)
    print("Digit Value : %d"%(digit_val))
    
#--------추가 -------
      #dht11 Control--------------------
    temperature = dhtDevice.temperature
    print( "{:.1f} C   % ".format(temperature) )
#--------------------
    time.sleep(2)

finally:
  GPIO.cleanup()
  spi.close()
</code>
</pre>
> 
> 성공된 출력 이미지
> 
> ![image](https://user-images.githubusercontent.com/100738591/209305622-25c467e3-cc98-4b9e-818b-d61c0851a97f.png)
