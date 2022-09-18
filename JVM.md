

## 📖  JVM

Java Virtual Machine의 줄임말.

직역하면 '자바를 실행하기 위한 가상 기계(컴퓨터)'라고 할 수 있다.

Java 는 OS에 종속적이지 않다는 특징을 가지고 있다. OS에 종속받지 않고 실행되기 위해선 OS 위에서 Java 를 실행시킬 무언가가 필요하다. 그게 바로 JVM이다.

**즉, OS에 종속받지 않고 CPU 가 Java를 인식, 실행할 수 있게 하는 가상 컴퓨터이다.**




![image](https://user-images.githubusercontent.com/49789734/190881336-48e43564-c9ef-4a58-9c1a-57204ccb69d5.png)


## 📌 관련 질문 

### ❓ JVM이란 무엇인가요?

✔️ JVM은 자바파일을 어떠한 OS에도 실행 시킬 수 있는 환경입니다. 

자세히 말하면, 우리가 스프링이나 자바를 개발할 때 쓰는 파일은 .java 입니다. 하지만 java 파일은 개발자가 볼 수 있는 파일이고 실제로 os에서 읽는 코드는 기계어가 필요합니다. 

이러한, 자바의 바이트 코드는 class 파일인데, JVM은 컴파일러로 통해 변환된 class 파일을 OS에 실행시켜 우리가 리눅스, window 등의 어떠한 OS에서도 자바를 사용할 수 있게 합니다.

JVM의 구조는 class 파일을 메모리(Runtime Data Area)에 저장하는 **Class Loader**, JVM 메모리 영역이라고 불리는 **Runtime Data Area**, 

Runtime Data Area에 배치된 바이트 코드를 실행시키는 **Excution Engine** 그리고 불필요한 메모리를 정리하는 **가비지 컬렉션**이 있습니다.

### ❓ JVM의 구조에 대해서 설명하시오?

✔️ JVM은 크게 4가지로 설명드릴 수 있습니다. 

JVM의 구조는 컴파일된 class 파일을 메모리(Runtime Data Area)에 저장하는 **Class Loader**, JVM 메모리 영역이라고 불리는 **Runtime Data Area**, 

Runtime Data Area에 배치된 바이트 코드를 실행시키는 **Excution Engine** 그리고 불필요한 메모리를 정리하는 **가비지 컬렉션**이 있습니다.


### ❓ JVM에서 클래스 로더 역할은?

✔️ 


### ❓ 자바 메모리 영역에 대해서 아시나요?

✔️ 


### ❓ Excution Engine에 대해서 더 자세히 말씀해 주세요?

✔️

💡 [JIT](https://github.com/no-in/tech-study/wiki/JIT), [인터프리터 컴파일러](https://github.com/no-in/tech-study/wiki/%EC%9D%B8%ED%84%B0%ED%94%84%EB%A6%AC%ED%84%B0%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC)


### ❓ 가비지 컬랙션은 무엇인가요?

✔️

💡 [가비지컬렉션](https://github.com/no-in/tech-study/wiki/%EA%B0%80%EB%B9%84%EC%A7%80%EC%BB%AC%EB%A0%89%EC%85%98)

## 📗 참고하면 좋은 자료 

- [JVM 큰 구조로 된 그림은 여기가 가장 좋은듯, 단어 별 설명](https://willseungh0.tistory.com/93)

- [전반적인 JVM 흐름 정리 잘됨](https://doozi0316.tistory.com/entry/1%EC%A3%BC%EC%B0%A8-JVM%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%9E%90%EB%B0%94-%EC%BD%94%EB%93%9C%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B2%83%EC%9D%B8%EA%B0%80)
