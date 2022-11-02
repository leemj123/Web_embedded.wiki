## Raspberry pi에서 Node-Red를 설치하여 온,습도 값을 받아보자!


### Node-Red 설치하기
> NodeRed를 설치하기 앞서 라즈베리파이를 최신화 시켜줍니다.
> `sudo apt update`
> 
> 업데이트 후 NodeRed를 설치합니다
> `bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`
> 
> <img width="450" alt="11" src="https://user-images.githubusercontent.com/100738591/195051997-56909b7e-7abd-4478-877f-d6483cb4c59f.PNG">
> 
> 나오는 두개의 y/n 선택지에 모두 y를 입력 해줍니다.
> 
> ..설치중..
> 
> <img width="450" alt="12" src="https://user-images.githubusercontent.com/100738591/195052337-9a51bca6-23d7-4b2a-8e5a-9703d73b3f95.PNG">
> 
> 완료되면 node-red를 입력하여 Node Red를 실행시켜줍니다.
> 
> <img width="450" alt="13" src="https://user-images.githubusercontent.com/100738591/195056811-d87b77a0-7272-4c0f-af01-7ff7caea8ddf.PNG">
> 
### NodeRed에 접속해봅시다!
> 브라우저에 `http://라즈베리파이IP:1880`을 입력하여 라즈베리파이에서 동작하고있는 NodeRed로 접속해줍니다. [https 아닙니다!]
> 
> 온,습도값을 가져오기 위해 DHT 팔랫트를 설치합시다! 
> 오른쪽 메뉴에 팔랫트 관리를 클릭합니다.
> 
> <img width="450" alt="14" src="https://user-images.githubusercontent.com/100738591/195058611-41ea4bcd-e47e-4524-8a5d-68fce9f12fb8.PNG">
> 
> 설치 가능한 노드에서 `node-red-contrib-dht-sensor`를 설치해줍니다
> 
> <img width="450" alt="15" src="https://user-images.githubusercontent.com/100738591/195058898-c39fdc29-fee6-4352-a909-e8d372ae0a3e.PNG">
> 
> 메뉴에서 가져오기를 누른후
> json파일 형식을 가져다 붙입니다
> 
> <img width="571" alt="16" src="https://user-images.githubusercontent.com/100738591/195060474-b8fbc3b3-ca16-4f48-9d7f-c326b31097aa.PNG">
>
> rpi-dht22를 사진과 같이 수정해줍니다
> 
> <img width="602" alt="17" src="https://user-images.githubusercontent.com/100738591/195062467-dc2f06dc-0a39-4e35-b0ec-827e0e62004b.PNG">
> 
> 배포하기 클릭!
> 잘 실행됐는지 로그를 통해 확인해보겠습니다.
> 우측 상단의 `메뉴바 클릭=> 창 => 우측 사이드 바 보이기` 체크
> 
> <img width="450" alt="18" src="https://user-images.githubusercontent.com/100738591/195245626-ad615d24-58f8-4dc2-8651-9f9c72642ea6.PNG">
>
> 디버그 콘솔을 띄운 후 타임스템프 왼쪽의 버튼을 눌러 inject처리 실행!
>
>![19](https://user-images.githubusercontent.com/100738591/195246052-370d7fd3-9fd6-49e7-9442-a62b9e2b0938.PNG)
>
> 센서 작동 확인 완료입니다.
> 
> <img width="450" alt="20" src="https://user-images.githubusercontent.com/100738591/195246467-2bcc5e24-51ee-40e8-9710-0f5deba00ffb.PNG">
> 
> 이번엔 1초 간격으로 온,습도를 받아와봅시다.
> 타임 스탬프의 반복 부분을 수정해봅시다. 
>
> <img width="450" alt="21" src="https://user-images.githubusercontent.com/100738591/195247202-043b041b-68dc-41d6-8ece-873e18a9faf2.PNG">
> 
> @@@결과 화면@@@
> 
> <img width="450" alt="22" src="https://user-images.githubusercontent.com/100738591/195247335-a5eb887e-d3f6-40ed-bf72-2edfa35cb8c1.PNG">


