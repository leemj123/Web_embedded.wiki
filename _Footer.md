```
#실행소스코드
import RPi.GPIO as GPIO
import time
import spidev

GPIO.setmode(GPIO.BCM)
DIGIT=23
GPIO.setp(DIGIT, GPIO.IN)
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

```