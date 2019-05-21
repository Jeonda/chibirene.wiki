#### "고성능, 저전력 NVIDIA Jetson 시스템은 인공 지능(AI) 성능을 가장 많이 필요로 하는 첨단 분야에서 이를 제공"(NVIDIA 홈페이지)  
Jetson 디바이스 중 가장 작은 크기  
128개의 NVIDIA CUDA® 코어 NVIDIA Maxwell™ 아키텍처  
쿼드 코어 ARM® Cortex®-A57 MPCore 프로세서  
4GB 64비트 LPDDR4  
16GB eMMC 5.1 플래시  


![](https://lh3.googleusercontent.com/PS03YhtJ-YbIFtjSvXpvq0shNY82j_tLGcY_0J1LRZFLZT6NiUtRkQGgAXEHfgDWsXnyx-TfmaFs8-PC_ZlczU7j8TOKHE8GnldrEH_esy7NoCukVgRM-KrLvVFL5CQyyEavPBwY8sk)


# 0. 개인적인 생각  
저전력 온보드 장치로서 라즈베리파이와 비슷한 크기이다.   
Jetson TX2에 비하면 성능이야 당연히 낮지만 그만큼 저렴한 가격과 별도의 캐리어 보드(20~30만원 상당)가 필요없다는것이 큰 장점이라 생각한다.
USB C type과 오디오출력단자, RTC 자리가 있음에도 추가하지 않은건 단가(?)때문이거나 추후 업그레이드 버전이 나올수도 있음을 짐작해볼수있다.

# 1. 준비하기  
Jetson Nano를 가지기 위해서는 직구를 하던가 한컴MDS 에서 주문할 수 있다  
[구매하기](http://www.mdsshop.co.kr/product/detail.html?product_no=134&cate_no=1&display_group=6)
(4월 초에 구매했지만 재고탓에 한달정도 기다렸고 요즘은 어떤지 모르겠다)  
구매시 물류비 10500원 을 추가하는 이상한 옵션만 있었지만 요즘은 jetpack까지 설치된 sd 카드와 wifi 모듈도 같이 판매를 한다.   
별도의 저장장치가 포함되어 있지 않기에 microSD 카드를 구매하여야 하며, 최소 16GB 이상의 스펙을 요구한다.(Jetbot 프로젝트를 구동하기 위해서는 64GB 이상의 용량이 필요하니 여유있게 큰 용량의 SD카드를 구매하자)  
USB wifi동글을 사용해도 되지만 추후 블루투스 등의 확장성을 고려한다면 모듈을 구매하는편이 좋은것같다.  
* usb 동글은 Edimax EW-7811Un 권장하고 있으며, wifi 모듈은 Intel 8265NGW 을 권장하고 있다. 
* 권장의 의미는 여러 사용자가 다양한 모델을 사용해보고 있지만 더 상위의 모듈이더라도 지원 되지 않는 경우를 보았다.
* 위 wifi 모듈은 레노버 또는 HP 노트북에 들어가는 모듈이므로 혹시 집에 안쓰는 노트북이 있다면 뜯어보자!!  
* 중고나라나 알리에서도 저렴하게 판매를 하고 있다. 글쓴이가 구입한 알리 경로는 다음과 같다. [Intel 8265 NGW](https://www.aliexpress.com/item/Dual-Band-2-4G-5Ghz-Wifi-Bluetooth-Wlan-For-Intel-8265NGW-Wireless-AC-8265-NGFF-802/32847646700.html?spm=a2g0s.9042311.0.0.76bf4c4dQGU4mD)  
* 이 외 Jetbot 에 필요한 부품 스펙 또는 경로는 다음과 같다.[하드웨어 리스트](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/bill-of-materials)
  

# 2. 시작하기  
[Jetson Nano 시작하기](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write)
이곳에서 우분투 기반의 Jetpack이 포함된 파일을 다운로드 하여 SD카드에 퓨징할 수 있도록 친절하게 알려주고 있다.  
* 가능하면 Etcher 프로그램으로 하는게 제일 속편하다. 명령어로는 SD카드 인식 상태에 따라 명령어를 다르게 해야한다.

# 2-1. 시작하기 전원문제    
한국어로 된 Jetson nano에 대한 여러 블로그나 또는 뉴스.. 정보들 또한 'NVIDIA 시작하기'에서 조차 5V 2A 를 권장하고 있다. Micro-USB 로 전원을 인가하라고 하지만 글쓴이는 아무리 해도 작동이 되지 않았다.  
결론은 불가능하며, Jetbot 같은 독립된 구동 환경에서 Micro-USB를 통해 작동을 할 수 있다.  
그렇다면, 모니터와 키보드, 마우스 등의 부가장치를 함께 구동하여 작업하는 환경에서는 어떻게 해야할까 ? 5V 4A 별도 어댑터를 통해 전원을 인가하여야 한다.  
* Nano는 세가지 방식으로 전원인가를 할 수 있는데 Micro-usb, GPIO Header(2개의 5V 3A Pin이 존재하며, 총 6A까지 가능), 그리고 Barrel Jack 커넥터를 통한 5V 4A 방식이 있다.
* Jetson Nano 모듈만 가동하는데 10와트가 필요하다. 간단하게 생각해보더라도 5V 2A의 Micro-USB로 전체 키트를 구동하는데 부족함을 알수있다.  
* Barrel Jack을 통해 5V 4A를 인가해주자.   

추천하기로는 Adafruit 4A @ 5V power supply를 사용하라고 하지만 대부분 아마존이라 네이버 검색을 통해 제일 만만한곳을 골라보았따. [5V4A어댑터 구매처](http://www.compuzone.co.kr/product/product_detail.htm?ProductNo=507309&banner_check=naver&NaPm=ct%3Djv4y7pv4%7Cci%3D18293e8d8fd9bc012113ceb5bb13ff365f2f4b29%7Ctr%3Dslsl%7Csn%3D116863%7Chk%3De14183a23602aa682db413db557ee0a32aed871c) Barrel Jack 외경 내경이 5.5mm / 2.1mm임을 주의하여야 한다.  

추가로 Micro-USB 전원사용이 기본설정되어 있으므로, 점퍼커넥트를 통해 하드웨어적으로 Barrel Jack 쪽을 사용할거라고 해주어야 한다. 방법은 점퍼커넥터로 J48 핀에 꽂아주어야 한다. [디바이스마트](https://www.devicemart.co.kr/goods/view?no=1077104)  
팁이라면.. 주변에 오래된 구형 HDD가 있다면 핀을 한번 살펴보자. 그곳에 원하는것이 꽂혀있을 수 있다!! 글쓴이는 그렇게 겟
![](https://lh4.googleusercontent.com/6fBx4caU2oF53QYhVBW4fJwEseXck-SEpfvDeyZCRdhKJxt9ocktJxgShBDQlxhvV0v7hNjRmEmnIS7scGA3ZD9fMEjzJ_HSqTRIwBGQDOpMze-glvjgMlo6tysmVSzWFw7MgiSXlwk)

-------추가 수정
NVIDIA 포럼에서 2.5A 출력이 되는 어댑터를 통해 Micro-USB 연결시 부팅이 되는걸 검증했다고 한다. 
주변에 USB 어댑터 중 2.5A이상 되는게 있다면 연결해보면 부팅이 될 것으로 판단된다. 



# 2-2. 시작하기 Display
NVIDA에서는 Nano의 Display가 HDMI or DP를 지원하며 HDMI to DVI는 지원하지 않는다고 기술하고 있다.  
HDMI to RGB도 지원하지 않으며 DP to DVI or RGB도 지원하지 않음을 확인하였다.  

# 2-2. 시작하기 부팅
퓨징된 microSD 카드와 5V 4A의 Barrel Jack 연결, HDMI or DP 직접 연결한 모니터까지 모두 연결하였다면 전원을 인가하여보자. 
일반 데스크탑이나 노트북에 비해서는 부팅이 다소 느리니 인내심을 가지고 기다리면 NVIDIA 로고가 화면에 뜨면서 부팅됨을 확인할수있다.



  

