## 📖  gc가 없어질 객체 어떻게찾는지

### ❓ gc가 없어질 객체를 어떻게 찾나요?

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