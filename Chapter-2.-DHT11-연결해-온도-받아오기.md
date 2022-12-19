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
mydht11 = adafruit_dht.DHT22(board.D20, use_pulseio=False)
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
      #DHT11 Control
    temperature_c = mydht11.temperature # 섭씨 온도
    temperature_f = temperature_c * (9 / 5) + 32 # 화씨 온도
    humidity = mydht11.humidity # 습도
    print(
        "Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(
            temperature_f, temperature_c, humidity
         )
    )
except RuntimeError as error:
    print(error.args[0])
    time.sleep(2.0)
except Exception as error:
    mydht11.exit()
    raise error
#--------------------

finally:
  GPIO.cleanup()
  spi.close()
</code>
</pre>
> 
> 실제 