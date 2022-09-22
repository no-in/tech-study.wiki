## 📖  Array(배열) Vs Linked List(연결리스트)

 
+ Vector 까지 같이 비교 



### 📌 공통점 

 선형 구조, 실제로 보이는 건 똑같다. 

### 📌 차이점

### Vector

Vector는 가장 오래전 사용 되었던 자료구조, **“무조건 동기화”** 이기 때문에 단일 스레드 처리에서는 ArrayList나 LinkedList보다 성능 떨어짐

 
💡 [Vector 문제점 링크](https://linuxism.ustd.ip.or.kr/841)

###  ArrayList

- Array 라는 이름이 들어갔다싶이 인덱스를 가지고 있어서 검색에 용이하다.
- 하지만 삽입/삭제를 하려면 중간에 이빨 나간 곳을 전부 한칸씩 땡기거나 뒤로 밀어야하기 때문에 삽입과 삭제가 빈번한 데이터인 경우에는 부적합하다.
- Vector와 달리 동기화를 보장해주지 못하고, 공간이 모자를 때는 모자른 만큼만 공간을 확보한다.

 
💡 [Array와 ArrayList 차이 요약](https://dev-coco.tistory.com/15)
💡 [Array와 ArrayList 차이 심화](https://velog.io/@humblechoi/%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-Array-vs-ArrayList)


### LinkedList

- 노드(데이터와 다음 노드로 연결시킬 주소지)들이 줄줄이 연결된 녀석이다.
- 맨 마지막에 있는 녀석을 검색해야한다면 처음부터 끝까지 노드를 타고 줄줄이 이동해야해서 검색에는 적합하지 않다.
- 하지만 삭제/삽입을 할 때는 중간에 해당 노드의 주소지만 바꿔주면 되므로 삽입/삭제가 빈번한 데이터에 적합하다.

💡 [원본](https://perfectacle.github.io/2017/08/02/vector-array-list-linked-list/)

###  📌 요약



#### Vector

 - ArrayList의 구형버전
 - 모든 메서드가 동기화 되어있음. 잘 쓰이지 않음.


#### ArrayList 

- 단방향 포인터 구조로 각 데이터에 대한 인덱스를 가지고 있어 조회(검색)가 빠름 (순차적인 접근에 강점)

- 크기를 마음대로 조절할수 있다.

- 데이터 삽입/삭제 느림


#### LinkedList 

- 양방향 포인터 구조로 데이터의 삽입,삭제가 빈번할 경우 데이터의 위치 정보만 수정하면 되기에 유용

- 데이터의 삽입/삭제 빠름

- 스택, 큐 , 양방향 큐 등을 만들기 위한 용도로 쓰임

- 데이터의 검색기능이 느리다.(처음부터 순차적으로 노드를 순회해야 하기 때문에)

​




### 📌  간단하게 ArrayList 검색 많이 할 때, LinkedList 삽입 삭제 많을 때
