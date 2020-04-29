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
text 모드로 진입 (메모리 확보위해)
sudo systemctl enable multi-user.target
sudo systemctl set-default multi-user.target
wifi 설정하기 
4-edit the hostname /etc/hostname and /etc/hosts
5-edit /etc/network/interfaces so it looked like this:
auto wlan0
iface wlan0 inet dhcp
wpa-driver wext
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
6-create /etc/wpa_supplicant/wpa_supplicant.conf so it looked like this:
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
ssid="SD-DIYRoboCar"
psk="SDrobocars2017"
id_str="home"
priority=30
}


메모리 스왑 필요 함~~
https://opencourse.tistory.com/224
https://www.jetsonhacks.com/2019/04/14/jetson-nano-use-more-memory/



To disable GUI on boot, run:
$sudo systemctl set-default multi-user.target
To enable GUI again issue the command:
$sudo systemctl set-default graphical.target
To start Gui session on a system without a current GUI just execute:
$sudo systemctl start gdm3.service
memory check
$ free -m