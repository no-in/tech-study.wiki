

## 📖  JVM

Java Virtual Machine의 줄임말.

직역하면 '자바를 실행하기 위한 가상 기계(컴퓨터)'라고 할 수 있다.

Java 는 OS에 종속적이지 않다는 특징을 가지고 있다. OS에 종속받지 않고 실행되기 위해선 OS 위에서 Java 를 실행시킬 무언가가 필요하다. 그게 바로 JVM이다.

**즉, OS에 종속받지 않고 CPU 가 Java를 인식, 실행할 수 있게 하는 가상 컴퓨터이다.**




![image](https://user-images.githubusercontent.com/49789734/190881336-48e43564-c9ef-4a58-9c1a-57204ccb69d5.png)


## 📌 관련 질문 

### ❓ JVM이란 무엇인가요?

✔️ JVM은 자바파일을 어떠한 OS에도 실행 시킬 수 있는 환경입니다. 

자세히 말하면, 우리가 스프링이나 자바를 개발할 때 쓰는 파일은 .java입니다. 하지만 java 파일은 개발자가 볼 수 있는 확장자이고 실제로 os에서 읽을 수 있는 바이트 코드가 필요합니다. 

이러한, 자바의 바이트 코드는 class 파일인데, JVM은 컴파일러로 통해 변환된 class 파일을 OS에 실행시켜 우리가 리눅스, window 등의 어떠한 OS에서도 자바를 사용할 수 있게 합니다.

JVM의 구조는 class 파일을 메모리(Runtime Data Area)에 저장하는 **Class Loader**, JVM 메모리 영역이라고 불리는 **Runtime Data Area**, 

Runtime Data Area에 배치된 바이트 코드를 실행시키는 **Excution Engine** 그리고 불필요한 메모리를 정리하는 **가비지 컬렉션**이 있습니다.

<br/>

### ❓ JVM의 구조에 대해서 설명하시오?

✔️ JVM은 크게 4가지로 설명드릴 수 있습니다. 

JVM의 구조는 컴파일된 class 파일을 메모리(Runtime Data Area)에 저장하는 **Class Loader**, JVM 메모리 영역이라고 불리는 **Runtime Data Area**, 

Runtime Data Area에 배치된 바이트 코드를 실행시키는 **Excution Engine** 그리고 불필요한 메모리를 정리하는 **가비지 컬렉션**이 있습니다.

<br/>

### ❓ 컴파일 VS 런타임 

![image](https://user-images.githubusercontent.com/49789734/190882491-e8fef23c-a10a-47ef-a477-a2a17e6bace5.png)

``````````
자바 프로그램 동작방식
.java 프로그래밍 -> 자바 컴파일러 -> .class 바이트코드 -> JIT 컴파일러 -> 기계어
``````````


✔️ 예를들어 저희가 개발할 때 쓰는 java파일은 누구나 알아볼 수 있는 기계어입니다. 이러한 기계어를 JVM 등 어셈블리어(저수준 언어)로 변경하는 **컴파일**이라고 합니다. 그리고 정상적으로 컴파일 된 응용 프로그램이 실행 중일 때를 **런타임**이라고 합니다.


💡 타입별 오류 구분

- 컴파일 타임 구문 오류 (Systax Error), 타입 참조 오류 (Type Check Error)

- 런타임 터암 오류 0 나누기 오류, 널 (Null) 참조 오류, 메모리 부족 오류

<br/>


### ❓ JVM에서 클래스 로더 역할은?

✔️  클래스 로더는 런타임 중에 JVM의 메소드 영역에 동적으로 Java 클래스를 로드하는 역할을 한다. 클래스 로더에는 로딩, 링크, 초기화 단계로 나뉘어져 있다.

💡 [로딩,링크,초기화 상세](https://steady-coding.tistory.com/593)

<br/>

### ❓ 자바 메모리 영역에 대해서 아시나요?

✔️  Method, Heap, 스택, PC 레지스터, 네이티브 메소드 5가지 영역으로 나뉩니다.

각각을 간단히만 설명 드리면 

- 메소드 영역은 모든 쓰레드가 공유하는 메모리로 클래스, 인터페이스, 메소드, 필드, Static 변수 등 바이트 코드를 저장하고 있습니다.

- PC 레지스터 영역은 쓰레드가 시작될 때 생성되며 생성된 쓰레드가 무슨 명령으로 실행해야할 지 기록하는 JVM 명령 주소를 가집니다. 

- 자바 외 언어로 작성된 네이티브 코드를 저장합니다.

그리고 가장 중요하다고 생각하는 스택영역, 힙영역에 대해서 말씀드리겠습니다.

- 스택영역은 메서드 호출 시마다 각각의 스택 프레임(그 메서드만을 위한 공간)을 생성합니다. 그리고 메서드 안에서 사용되는 값들을 저장하고, 호출된 메서드의 매개변수, 지역변수, 리턴 값 및 연산 시 일어나는 값들을 임시로 저장합니다. 마지막으로, 메서드 수행이 끝나면 프레임별로 삭제합니다

- 힙영역은 모든 쓰레드가 공유하며, new 키워드로 생성된 객체와 배열이 생성되는 영역이고 가비지 컬렉션이 존재해 불필요한 메모리를 제거합니다.


![image](https://user-images.githubusercontent.com/49789734/190882220-9c2123d6-e2ad-4f7a-8c51-58a230ad454c.png)


💡 [영역별 역할 상세](https://steady-coding.tistory.com/305) 

<br/>

### ❓ Excution Engine에 대해서 더 자세히 말씀해 주세요?

✔️ 실행 엔진은 JVM 메모리에 적재된 클래스(바이트 코드)들을 기계어로 변경하여 명령어 단위로 실행합니다. 즉, 바이트 코드를 운영체제에 맞게 해석해주는 역할을 수행합니다. 

또한, 실행 엔진이 바이트 코드를 명령어 단위로 읽어서 수행하는데 JIT, 인터프리터 방식으로 두가지로 사용됩니다.

한번의 번역하는 정적 컴파일, 한줄씩 읽는 인터프리터 이것들의 장단점을 살린 인터프리터 + 컴파일 방식의 JIT 컴파일러이다 동적 컴파일이라고 부른다.

💡 [JIT](https://github.com/no-in/tech-study/wiki/JIT), [인터프리터 컴파일러](https://github.com/no-in/tech-study/wiki/%EC%9D%B8%ED%84%B0%ED%94%84%EB%A6%AC%ED%84%B0%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC)

<br/>


### ❓ 가비지 컬랙션은 무엇인가요?

✔️

💡 [가비지컬렉션](https://github.com/no-in/tech-study/wiki/%EA%B0%80%EB%B9%84%EC%A7%80%EC%BB%AC%EB%A0%89%EC%85%98)

<br/>

## 📗 참고하면 좋은 자료 

- [JVM 큰 구조로 된 그림은 여기가 가장 좋은듯, 단어 별 설명](https://willseungh0.tistory.com/93)

- [전반적인 JVM 흐름 정리 잘됨](https://doozi0316.tistory.com/entry/1%EC%A3%BC%EC%B0%A8-JVM%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%9E%90%EB%B0%94-%EC%BD%94%EB%93%9C%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B2%83%EC%9D%B8%EA%B0%80)
