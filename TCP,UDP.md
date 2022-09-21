## 📕TCP & UDP Architecture

![](https://miro.medium.com/max/720/1*x3YWeb6dpi86LSbvF20WJA.png)

### 📙TCP(Transmission Control Protocol)
👉전송계층의 연결지향 프로토콜으로 데이터를 메세지의 형태로 보내기 위한 방식

* 혼잡 제어(Congestion Control) & 흐름 제어(Flow Control)
* 3-way handshaking과정을 통해 연결, 4-way handshaking을 통해 해제
* 높은 신뢰성을 보장
* 패킷에 대한 응답을 해야하기 때문에 성능이 낮음 

### 📙UDP(User Datagram Protocol)
👉전송계층의 비연결지향 프로토콜으로 연결 절차를 거치지 않고 발신자가 일방적으로 데이터를 발신하는 방식

* 패킷 오버헤드가 적어 네트워크 부하가 감소
* 상대적으로 TCP보다 전송속도가 빠름

### 📘TCP vs UDP
||TCP|UDP|
|------|---|---|
|연결방식|연결형|비 연결형|
|전송 순서|전송 순서 보장⭕️|전송 순서 보장❌|
|수신 여부 확인|수신 여부 확인⭕️|수신 여부 확인❌|
|통신 방식|1:1 통신|1:1 / N:N / 1:N 통신 |
|신뢰성|높음|낮음|
|속도|느림|빠름|

***
## ❓3-way handshaking란
![tcp_ip_3way_4way_1](https://user-images.githubusercontent.com/64650583/191533425-4e95b73b-96c3-4aa3-9080-1b4241b252df.png)
* 연결하고자 하는 두 장치 간의 연결 확인 방식
> [#1]Client -> Server : 내 말 들려?  
> [#2]Server -> Client : 응 들려. 내 말은 들려?  
> [#3]Client -> Server : 응 들려!  
## ❓4-way handshaking란
![tcp4wayhandshake](https://user-images.githubusercontent.com/64650583/191533461-07098fb7-d5fd-4a10-b945-da9679a51469.png)
* 두 장치 간의 해제 할 때 주고 받는 확인 방식
> [#1]Client -> Server : 이게 마지막이야~. 이제 끝!  
> [#2]Server -> Client : 알겠어. 잠시만  
> [#3]Server -> Client : 다 받았어! 이제 끊을게~  
> [#3]Client -> Server : 알겠어~    

## ❓혼잡 제어(Congestion Control) & 흐름 제어(Flow Control)란
* 흐름제어는 데이터를 송신하는 곳과 수신하는 곳의 데이터 처리 속도를 조절하여 수신자의 버퍼 오버플로우를 방지하는 하는것입니다.
* 혼잡제어는 네트워크 내의 패킷 수가 넘치게 증가하지 않도록 방지하는 것입니다. 만약 정보의 소통량이 과다하면패킷을 조금만 전송하여 혼잡 붕괴 현상이 일어나는 것을 막습니다.
