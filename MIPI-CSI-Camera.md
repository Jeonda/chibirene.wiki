라즈베리파이와 같은 MIPI-CSI 카메를 Jetson Nano에 연결이 가능하다.  
먼저 Nano의 Develop Kit의 카메라 커넥터 부분에 연결을 한다.
커넥터는 위로 살포시 들어 당겨주면 카메라 케이블을 꽂을 수 있게 빠지게 된다.  
카메라 파란색 리본이 바깥을 향하게 하고 커넥터 부분이 키트 안쪽을 향하게 하여 꽂으면 설치는 끝이다.  

설치 후 동작여부 확인은 터미널에서 아래 코드를 입력하면 된다.  
$ gst-launch-1.0 nvarguscamerasrc ! 'video/x-raw(memory:NVMM),width=3820, height=2464, framerate=21/1, format=NV12' ! nvvidconv flip-method=0 ! 'video/x-raw,width=960, height=616' ! nvvidconv ! nvegltransform ! nveglglessink -e

종료는 Ctrl+C 버튼을 누른다.

아래 링크된 코드를 통해 카메라의 여러 샘플 코드를 확인해볼 수 있다.
[jetsonhacksnano-camera](https://github.com/jetsonhacksnano/CSI-Camera)