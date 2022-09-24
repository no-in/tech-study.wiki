## 📕IoC(Inversion of Control)
### what is IoC?
* 스프링 애플리케이션에서는 오브젝트(빈)의 생성과 의존 관계 설정, 사용, 제거 등의 작업을 애플리케이션 코드 대신 스프링 컨테이너가 담당한다
* 이를 스프링 컨테이너가 코드 대신 오브젝트에 대한 제어권을 갖고 있다고 해서 IoC라고 부른다.  
* 제어의 흐름을 사용자가 컨트롤하지 않고 위임한 특별한 객체에 모든 것을 맡기는 것
### why use IoC?
* 객체를 관리해주는 프레임워크와 내가 구현 하고자 하는 부분으로 역할과 관심을 분리해 응집도를 높이고 결합도를 낮추며,  
이에 따라 변경에 유연한 코드를 작성 할 수 있는 구조가 될 수 있기 때문에 제어를 역전한 것이다.

![다운로드](https://user-images.githubusercontent.com/64650583/192096639-b935420b-0245-4ec0-a38d-5297aabe92a5.png)   
![다운로드 (1)](https://user-images.githubusercontent.com/64650583/192096665-547d0867-9ad3-4eef-b016-efd02fc71505.png)

***
## ❓ IoC Conatiner에 대해서는 알고 있나요?
* Bean 즉, IoC Container에서 관리하는 객체의 생성과 관계설정, 사용, 제거 등의 전체 라이프 사이클을 관리해주는 작업을 하는 컨테이너

## ❓ Spring IoC Container의 Bean 등록 방법
* xml 설정파일을 이용해서 Bean 등록, @Annotatation을 통해 Bean 등록


https://steady-coding.tistory.com/600
