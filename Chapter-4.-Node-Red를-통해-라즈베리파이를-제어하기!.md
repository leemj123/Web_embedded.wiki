## 개인프로젝트 : Smart Flowerpot
*** 
### Node-Red를 통해 라즈베리파이를 제어하기!
> 터미널에서 node-red를 입력해 시작해줍니다
> 
>  공통 프로젝트 6주차를 참고하여 기본적인 틀을 잡아줍니다.
>  개인 프로젝트에서는 습도는 필요하지 않기때문에 온도만 대시보드를 만들어주겠습니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208742869-f0dd177b-8664-4d66-9894-55b2eb727b8d.png)
> 
> DashBoard에서 chart 형식을 끌어와 설정해줍니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208743154-8f260739-bd89-4062-b6cb-5770a7c23d92.png)
> 
> 보여지는 형식으로 1주간의 데이터를 저장할 수 있습니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208743771-0c6303fc-dd21-4dff-9a3a-6e5b624f19f4.png)
> 
> *** 
> DHT11의 온도로 LED를 제어하려면 다음 3가지를 노드 끌어 옵니다.
> > * rpi-output 노드 [ led 제어 ]
> > * 데이터에 따라 0,1로 바꿔줄 change 노드
> > * switch 노드
> 
> ![image](https://user-images.githubusercontent.com/100738591/208744270-7e953962-3d38-47f2-881c-42d5845cb19f.png)
> 
> switch 노드를 통해 10도 미만이면 1번 change로, 10도 초과면 2번 change로 보냅니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208744611-1c877a3a-791c-4d05-a040-1525a19d085e.png)
> 
> change 노드를 통해 들어온 msg.payload 값을 0 과 1 로 바꿔 LED를 제어합니다.
> 0이면 ON / 1이면 OFF로 인식합니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208745047-80fdf68e-1093-4c32-9cfa-dbec3d3b9c07.png)
> 
> 
> rpi-output 설정입니다.
> 데이터를 날릴 GPIO를 설정해줬습니다.
> rpi-output은 0과 1의 데이터만 인식 가능합니다.
> 
> ![image](https://user-images.githubusercontent.com/100738591/208745331-d01d10a5-c2b6-4a4f-b650-a53abf190d99.png)






