

## 📖  Stack Vs Queue

 

### 📌 스택

![image](https://user-images.githubusercontent.com/49789734/191207140-42b63d29-b334-4a67-82cf-138be453f065.png)


- 후입선출(LIFO, Last-In-First-Out) 구조
- 스택이 원소가 없으면 stack underflow, 넘치는 경우 stack overflow

### 📌 큐

![image](https://user-images.githubusercontent.com/49789734/191207630-ddc2a89c-ce41-4d0e-b3fb-4245bb3f9c8c.png)

- 선입선출(FIFO, First in first out) 방식


## 📌 관련 질문 

### ❓ 스택과 큐에 개념은 알겠지만 관련해서 실제로 어디에 쓰일까요??

✔️  스택은 알고리즘을 풀면서 바로 최신으로 돌아가야하는 역순, 괄호, DFS 등 접해봤고, 웹 브라우저 방문기록 (뒤로 가기), 실행 취소 등 개발에서 사용할 것 같습니다.

✔️  큐는 입력된 순서대로 처리해야 하는 프로그램에서 사용되고 알고리즘에서 BFS 실제 개발에서는 캐시, 프로세스 관리 등에서 쓰이는걸로 알고 있습니다.


### ❓ 선형 큐의 문제점 개선사항

✔️  [문제점 및 원형 큐](https://chanhuiseok.github.io/posts/algo-26/)


### ❓ 프로그램에서 발생하는 스택 오버플로우에 대해서 자세하게 말해주세요


✔️ 

알고리즘을 풀다보면 Stack Overflow를 접하기도 합니다. 거의 저의 실수로 발생하는데요,,  

Stack Overflow는 메모리가 지정된 범위를 넘어갈 때 발생합니다. 자바에서 Stack 메모리는 보통 지역 변수가 저장됩니다.

함수 내 지역변수를 선언하면 스택에 저장되고 빠져나오면 Stack 메모리에서 해제됩니다. 

이렇게 너무 큰 지역 변수를 선언하거나 함수를 재귀적으로 무한정 호출하게 되면 stack overflow가 발생합니다. 



