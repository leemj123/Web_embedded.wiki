## 웹캠을 raspi에 연결후 node-red에서 영상을 출력해봅시다
*** 
> `sudo apt-get update`
> 
> 먼저 업데이트부터 해줍니다.
> 
> `sudo apt install fswebcam`
> 
> 명령어를 통해 웹캠의 패키지를 다운 받아줍니다.
> 
> <img width="483" alt="61" src="https://user-images.githubusercontent.com/100738591/197842163-03a5f45f-d579-4608-ab63-3f54450d1a73.PNG">
> 
> `node-red`를 실행시켜주겠습니다.
> 
> node-red 페이지에서 3개의 팔렛트를 추가해줍니다.
> 
> node-red-node-base64 추가
> 
> <img width="450" alt="62" src="https://user-images.githubusercontent.com/100738591/197842926-ecd99be5-8c1b-406e-93ac-f54fe9584f8d.PNG">
> 
> node-red-contrib-usbcamera 추가
> 
> <img width="450" alt="63" src="https://user-images.githubusercontent.com/100738591/197843299-8b941285-9e5a-45ca-9037-d04d0cf28022.PNG">
> 
> node-red-contrib-image-output 추가
> 
> <img width="450" alt="69" src="https://user-images.githubusercontent.com/100738591/197916599-d5726498-9765-4fe5-8efe-0643ada2d594.PNG">
> 
*** 
### injection node 구성
*** 
> 이제 노드들을 끌어와 구성을 맞춰봅시다.
> 카메라 노드, 출력노드를 가져옵니다.
> 
> <img width="450" alt="67" src="https://user-images.githubusercontent.com/100738591/197916869-90999ead-c1e3-4e0e-b50a-21e90f336e66.PNG">
> 
> 카메라 노드를 수정하여 file mode를 Buffer로 수정해줍니다.
> 
> <img width="450" alt="68" src="https://user-images.githubusercontent.com/100738591/197917075-6cf33d83-d603-44f9-a38b-0a0664e275bc.PNG">
> 
> 배포하기를 눌러 테스트 해봅니다!
> 
> 이제 대시보드를 통해 이미지를 볼 수 있도록 세팅해봅시다
> 밑의 3개의 노드를 끌고와서 순서대로 연결시켜줍니다.
> * base64
> * { template
> * </> template
> 
> <img width="450" alt="70" src="https://user-images.githubusercontent.com/100738591/197917847-1acf828e-eb23-459a-a2e2-21dbf7fbc84c.PNG">
> 
> { template를 설정을 통해 이미지 출력형식을 지정 해주겠습니다.
> 사진과 같이 입력해줍니다.
> 
> <img width="450" height="240" src="data:image/png;base64,{{payload}}">
> 
> <img width="524" alt="71" src="https://user-images.githubusercontent.com/100738591/197918330-432d11fb-207e-453b-acf1-1b89a4a70144.PNG">
> 
> 대시보드를 담당하는 </>template 설정 차례입니다.
> * Group을 원하는 곳으로 지정시켜줍니다.
> * size를 원하는 사이즈로 설정하여 출력 영상의 크기를 조절합니다.
> 
> <img width="450" alt="72" src="https://user-images.githubusercontent.com/100738591/197918689-d59bee2d-2efa-40f3-bfbe-04ea6da2035a.PNG">
> 
### dashboard가 잘 작동하는지 확인으로 마무리하겠습니다.
> 대쉬보드로 이동해줍니다.
> 
> <img width="450" alt="73" src="https://user-images.githubusercontent.com/100738591/197920958-096cb4bb-56fa-44b2-899d-c39a5d3b5916.PNG">
> 
> **잘 작동합니다!.**
> 
> <img width="450" alt="74" src="https://user-images.githubusercontent.com/100738591/197921454-0afe4c5b-3326-4bc1-9dae-b4e793a36a07.PNG">




