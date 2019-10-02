Software

* Etcher로 포팅시 SD카드 리더기 중요. 오류나는 리더기 많음
* 포팅 후 모니터 연결 후 와이파이만 접속하고 이후 모니터없이 jupyterlab에서 작업 
   - lxdm 설치 후 주변기기 제거하여 부팅하면 와이파이 연결이 안됨.
   - lxdm 설치 필요 : 메모리가 부족하면 카메라 관련 리소스를 많이 차지하여 예제 실행이 안됨

rsync 하기전에 sudo apt-get upgrade 와 update 필요
sudo apt update && sudo apt install -y rsync
$ rsync -rv   jetbot/notebooks/* /home/jetbot/Notebooks/

-------삭제
https://www.zaferarican.com/post/how-to-save-1gb-memory-on-jetson-nano-by-installing-lubuntu-desktop

lxdm 설치 후 wifi 자동 연결이 안된다. ㅠㅠ
https://medium.com/@jones.0bj3/wireless-networking-for-the-jetson-nano-and-rpi-504868dd1b3a
---------삭제


https://devtalk.nvidia.com/default/topic/1049266/jetson-nano/headless-os/2
