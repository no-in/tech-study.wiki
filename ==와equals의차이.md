## 📕==와 equals의차이
### what is ==?
* == 연산자는 비교하고자 하는 두개의 대상의 주소값을 비교

### what is equals?
* equals메소드는 비교하고자 하는 두개의 대상의 값 자체를 비교

### 📙리터럴 방식와 new 연산자를 이용한 방식
👉 리터럴 방식 ex) String str1 = "apple";  
  * string constant pool이라는 영역에 존재
  * string을 리터럴로 선언할 경우 내부적으로 String의 intern() 메서드가 호출되게 되고 intern() 메서드는 주어진 문자열이 string constant pool에 존재하는지 검색하고 있다면 그 주소값을 반환하고 없다면 string constant pool에 넣고 새로운 주소값을 반환


👉 new 연산자 ex) String str1 = new String("apple");  
  * Heap 영역에 존재하며 대상의 값 자체를 비교

***
## ❓ JAVA Call by Reference ? Call by Value ?
 * java의 기본형(boolean, char, byte, short, int long, float, double),참조형 모두가 Call by value
 * 💡 [참조](https://jackjeong.tistory.com/37)