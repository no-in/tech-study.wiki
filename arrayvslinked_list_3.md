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

### 📌  간단하게 ArrayList 검색 많이 할 때, LinkedList 삽입 삭제 많을 때
