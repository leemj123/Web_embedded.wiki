#3주차 임베디드 시스템 보고서
windows에 라즈베리 파이 설치하기!
---------------------------------------------------------------------------------
1.raspberrypi-OS imager다운로드 
[https://www.raspberrypi.com/software/]
![](https://1.bp.blogspot.com/-YO17M9Z7Nrk/Xmdn2-2N2GI/AAAAAAAAFXs/vh1DorhHvEsm0jPaxC5sQKHZx1aJK2KQwCLcBGAsYHQ/s1600/Raspberry%2BPi%2BImager.png)

2.imager를 sd카드에 설치하기
 > 1. hostname,password 설정
 > 1. SSID(네트워크 설정하기)
 > 1. 설정 저장 후 쓰기클릭

3.PUTTY 다운로드        
![](https://www.manualfactory.net/wp-content/uploads/how-to-use-putty-02.png)

4.VNC viewer 다운로드
![](https://t1.daumcdn.net/cfile/tistory/2475804258A2C8322B)

5.sd카드를 라즈베리파이에 장착 후 PUTTY 실행하여 imager에서 설정한 계정으로 로그인
 error) pc와 라즈베리파이가 같은 네트워크에 연결되어 있어야함

6.putty 커맨드에서 명령어 입력
> 1. sudo nano /boot/config.txt
> 1. hdmi_force_hotplug=1 의 # 제거-모니터 설정 없이 원격으로 사용하기 위함
> 1. sudo raspi-config
> 1. interface options - p3 VNC (VNC 연결을 위함)
> 1. Display options - D1 VNC Resolution - 1920x1080 (해상도)

7.VNC viewer 실행 후 상단바에 Raspberry 검색 후 실행

8.화면 확인
![](https://blog.kakaocdn.net/dn/bo8tbJ/btqZef5Qc4D/BPkbc6SeB344dT49AEo6nK/img.png)
