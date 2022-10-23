## 📕Static vs Volatile
### Static이란?
* Static 키워드를 통해 Static 영역에 할당된 메모리는 모든 객체가 공유하는 메모리
* Class는 Static 영역에 생성되고, new 연산을 통해 생성한 객체는 Heap영역
* Declaring a static variable in Java, **means that there will be only one copy, no matter how many objects of the class are created**. The variable will be accessible even with no Objects created at all. However, threads may have locally cached values of it.

### Volatile이란?
* volatile 은 Main Memory에 read & write를 보장하며 최적화를 하지않는 키워드입니다.
* 변수의 값을 Read할 때마다 CPU cache에 저장된 값이 아닌, Main Memory에서 읽는 것입니다.
* Multi Thread 환경에서 하나의 Thread만 Read&Write 하고, 다른 Thread들은Only Read가 보장되는 경우에 사용합니다.
* 만일 여러 Thread가 Write 하는 상황이라면 `synchronized`를 사용하여 원자성(atomic)을 보장해야 합니다.
![](https://i.imgur.com/FyT94FM.png)

### Static vs Volatile
* Even if you access a static value through multiple threads, each thread can have its local cached copy! 
![volatilevsstaticinjava](https://user-images.githubusercontent.com/64650583/197384618-28e0c792-ea9f-4d06-9344-4e07011562c7.png)
