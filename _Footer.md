```
#실행소스코드
impor RPi.GPIO as GPIO
import time
import spidev

GPIO setmode(GPIO.BCM)
DIGIT=23
GPIO.setp(DIGIT, GPIO.IN)
spi=spidev SpiDev()
spi open(0,.0)
spimax_speed_ hz-=500000

#ADC로 변환된 값을 가져오는 함수
def read_spiadc(adcChannel):
   adcValue=0
   buf =spi xfer2([1, (8w adechannel)<<4.0])
   adcValue = ((bum[1/83) <8)+buf 2
   return adcvalue
try:
  whileTrue:
    adcValue=read_spi_adc(0)
    print("토양수분: %d" %(adcValue))
    digit_val=GPIO.input(DIGIT)
    print("Digit Value : %d"%(digit_val))
    time.sleep(0.5)
finally:
  GPIO.cleanuo()
  spi.close()

```