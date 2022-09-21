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


***
