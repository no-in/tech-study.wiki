## 📖  gc알고리즘

### ❓ GC알고리즘을 설명해 주세요!

✔️ 대표적으로 Reference Counting, Mark And Sweep 2가지가 있습니다.



### 📌 Reference Counting

<img width="409" alt="image" src="https://user-images.githubusercontent.com/49789734/192089497-0b27d1b2-5662-40a2-a852-20475912343e.png">

  - Root Space : 스택의 로컬 변수, Method Area Static 변수, Native Method Stack의 JNI 참조 

<img width="361" alt="image" src="https://user-images.githubusercontent.com/49789734/192089539-f31f3d70-bcdf-4dcf-93bb-f8a8882a6ed8.png">

 - 객체의 몇가지 방법으로 접근할 수 있는지를 조사, 해당 객체 접근 방법 없다면(count :0) 삭제 대상

 - 순환참조 문제 



### 📌 Mark And Sweep

<img width="651" alt="image" src="https://user-images.githubusercontent.com/49789734/192089555-fb9281a8-7b60-448c-aa17-18619af7e35d.png">


- 순환참조 문제 해결

- Root 기준 연결된 것만 찾는다(Reachable). 나머지 없앰

- 의도적으로 GC를 실행시켜야 해서 Applicaiton 실행을 잠시 멈춰야한다.


### 📌JVM 힙영역

![image](https://user-images.githubusercontent.com/49789734/192089627-3f27634f-fd11-4eba-91e5-a61b54bc3dc3.png)

- Young, Old 영역으로 구분 각각 Minor, Major GC로 나눔
- Eden: 새로게 생긴 객체 할당되는 영역
- Survivor 0,1 은 Minor GC로 살아남은 영역, 둘 중 하나는 없어야함 

### 📌 GC 동작 방법 및 일어나는 과정

<img width="651" alt="image" src="https://user-images.githubusercontent.com/49789734/192089653-ce369d95-987a-4b59-baac-5b39c6824876.png">
<img width="651" alt="image" src="https://user-images.githubusercontent.com/49789734/192089664-08c8e6da-6c43-499c-90b7-aa2199d5c9fc.png">
<img width="651" alt="image" src="https://user-images.githubusercontent.com/49789734/192089670-1941d605-790b-462e-b1b4-7c9180d025cc.png">



``````````
1. 객체가 Eden 영역에 들어옴(age bit 0으로)
2. Eden영역에 객체들이 초과 할것 같다 -> 
3. Minor GC (mark and sweep) 진행
-> 루트로 부터 (Reachable) Survivor 0으로 옮겨짐 
-> 이떼 살아 남은 객체 age bit +1

3. 또 Minor GC (mark and sweep) 진행
-> 루트로 부터 (Reachable) Survivor 1로 옮겨짐, Survivor 0은 없어짐 
-> 이떼 살아 남은 객체 age bit +1

반복되다 보면 일정 age bit가 넘으면 Old 영역으로 보냄

4. 이러다 Old 영역도 꽉 차면 Major GC가 발생(Minor GC 보다 오래걸림)

``````````

### ❓ 왜 Old 와 Young으로 나누었을까?
<img width="351" alt="image" src="https://user-images.githubusercontent.com/49789734/192089849-f9503fb7-1a1c-4efb-8ca2-0aa2560c2ef1.png">

✔️  GC 설계자들이 어플리케이션을 분색해보니

 대분의 객체의 수명이 짧다고 파악, GC도 결국 비용인데 메모리의 특정 부분만을

 탐색하고 처리하는게 효율적이라고 생각 그래서 Young에서 최대한 찾아서 비용을 없애자




### 📌 결국 STOP THE WORLD 시감응 줄이는게 가장 중요

- 어플리케이션을 멈추는것
- 이 시간을 최적화 하는게 중요

### 📌 GC 방식

#### Serial GC

<img width="602" alt="image" src="https://user-images.githubusercontent.com/49789734/192089887-d5fdf20d-ce3d-43b2-982b-2e77cb9123ef.png">

- 하나의 스레드로 GC 실행 > STOP- THE WORLD 시간 길어짐 > 싱글스레드와 Heap이 작을때

#### Parallel GC (중요)

<img width="602" alt="image" src="https://user-images.githubusercontent.com/49789734/192089952-f8fdea6a-3a7f-4034-9dde-8ab076a7ff90.png">

- 여러개의 쓰레드로 GC를 실행

- 멀티코어 환경, JAVA8 기본 GC 방식

#### CMS GC 

<img width="602" alt="image" src="https://user-images.githubusercontent.com/49789734/192089957-c55b5794-1039-48e4-b436-80f0c1e9e94d.png">

- STOP THE WORLD 최소화하기 위해 고안

- GC, 어플리케이션과 동시 진행

- 메모리와 CPU를 많이사용하고 Mark And Sweep 과정후 Compaction (메모리 파편화 방지) 지원 X

#### G1 GC (Garbage First) (중요)
<img width="602" alt="image" src="https://user-images.githubusercontent.com/49789734/192090004-3d592104-f236-4429-984c-71b4cde676f4.png">

- 기존 힙영역을 여러 영역으로 쪼개 Old, Young을 나눔 (런타임에 따라 알아서 Region(리전) 튜닝)
- Java 9 이후 부터 기본. GC방식 


## 📌 관련 질문 

### ❓ GC 튜닝을 물어보면?

✔️ 
``````````
저는 아직 GC 튜닝을 한적이 없습니다 하지만 관련해서 중요하다는 걸 알았고 제가 공부한 내용을 나눠본다 생각하고 말씀드리겠습니다.
대부분 네이버 D2글의 포스팅을 참조했습니다. 사실 GC 튜닝은 성능 개선의 최선의 방법이라고 합니다. 우선 객체 개수의 수를. 줄이려는 코드 자체에서의 개선이 먼저 선행되어야합니다.
예를들어 String 대신 String builder 등을 쓰는것 처럼입니다

본격적으로 GC 튜닝을 하려면 2가지를 생각해야합니다.
Old 영역으로 넘어가는 객체 최소화 시키기, Major GC 시간 짧게 가져가야 합니다.
(왜냐 Stop the world 시간이 minor 보다 더 길다) 
그래서 Young과 Old의 영역을 잘 나누어야 합니다
영역의 크기가 크다면 GC가 가끔일어나지만 오래걸리고 
작다면 너무 자주 일어나기 때문입니다.
이렇기 때문에 크기를 적당히가 판단해야하는데

본인이 사용하는 어플리케션을 모니터링해서 알맞게 설정하는게 중요합니다.

실제로 JVM 모니터링인 jstat으로 프로젝트마다 크기 변경하면서 테스트 해봐야함 기본세팅힙사이즈, 맥스힙사이즈 등을 확인했습니다.

``````````
<img width="800" alt="image" src="https://user-images.githubusercontent.com/49789734/192090344-f7969c27-fa6e-4bb5-986c-05de61681124.png">

<img width="894" alt="image" src="https://user-images.githubusercontent.com/49789734/192090333-dac4fb70-847e-4dcb-8414-031026fa710e.png">
<img width="886" alt="image" src="https://user-images.githubusercontent.com/49789734/192090337-04f1a9e0-9c9f-4c05-8d9f-cc7f65afd760.png">

### ❓ GC 알고리즘을 설명해 주세요!, gc가 없어질 객체를 어떻게 찾나요? 

### ❓ major, minor GC 설명해주세요 

### ❓ JVM 힙영역 설명해주세요

### ❓ 왜 Old 와 Young으로 나누었을까?

### 📌 STOP THE WORLD 설명

💡[GC에서stop the world하는이유](https://github.com/no-in/tech-study/wiki/GC%EC%97%90%EC%84%9Cstop-the-world%ED%95%98%EB%8A%94%EC%9D%B4%EC%9C%A0)

### 📌 GC 방식 그리고 본인이 쓰고 있는 프로젝트의 GC 방식

### 📌 GC 튜닝 경험


## 💡 출처: 참고자료

[조엘 블로그](https://joel-dev.site/95)