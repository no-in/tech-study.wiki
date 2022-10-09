## 📕Generic
### what is Generic?
* 데이터의 타입(data type)을 일반화
* **클래스나 메소드에서 사용할 내부 데이터 타입을 컴파일 시에 미리 지정하는 방법**

### why is Generic?
* 컬렉션, 람다식(함수적 인터페이스), 스트링, NIO에서 널리 사용된다
* 런타임 오류를 제거하고 유형 안전성을 강화하기 위해 JDK 5에 도입
* 제네릭을 모르면 도큐먼트를 해석할 수 없다

### Benefits of Generic?
* 클래스나 메소드 내부에서 사용되는 객체의 타입 안정성을 높일 수 있습니다 (컴파일 시 강한 타입 체크를 할 수 있다)
* 비슷한 기능을 지원하는 경우 코드의 재사용성을 높일 수 있다
* 반환값에 대한 타입 변환 및 타입 검사에 들어가는 노력을 줄일 수 있습니다.

### Use Generic
```java
// 클래스
public class ClassName <T> { ... }

// 인터페이스
public Interface InterfaceName <T> { ... }

// 제네릭 타입을 두 개 이상 사용하는 경우(멀티 타입 파라미터)
public class MultiGeneric <K, V> { ... }

//  심볼릭
T : Object       <T>
E : Element      <E>
K : Key          <K>
V : Value        <V>
N : Number       <N>
```
---------
❓ 제너릭 메소드
* 제네릭 메서드는 데이터 타입 때문에 메서드를 오버로드 해야 하는 문제를 해결하는 기법이다
* 코드의 재사용성이 높아지며, object타입에 비해 안전한 코드를 작성할 수 있다.
```java
public <T> Box<T> boxing(T t){
    Box<T> box = new Box<T>();
    box.setT(t);
    return box;
} 
//리턴타입 변수 = <구체적타입> 메소드명(매개 값);
//리턴타입 변수 = 메소드명(매개값);
Box<Integer> box = <Integer> boxing(100);
Box<Integer> box = boxing(100);
```
```java
public class CoffeeMachine {

    public <T> Coffee makeCoffee(T capsule) {

        return new Coffee(capsule);
    }
}

CoffeeMachine coffeeMachine = new CoffeeMachine();
Colombian capsule = new Colombian();
coffeeMachine.<Colombian>makeCoffee(capsule);
coffeeMachine.makeCoffee(capsule); 
```
❓ 제한된 타입 파라미터
```java
Class Util2 {       //┌─▶ Number 포함 Number를 상속받은 짜식들 모두 가능
  public static <T extends Number> int compare(T t1, T t2) {
    double v1 = t1.doubleValue();
    double v2 = t2.doubleValue();

    return Double.compare(v1, v2);
  }
}
public class T04_GenericMethod {
  public static void main(String[] args) {

    int result1 = Util2.compare(10, 20); // AutoBoxing(Integer)
    System.out.println(result1); // -1

    int result2 = Util2.compare(3.14, 3);
    System.out.println(result2); // 1
    
    //Util2.compare("C", "JAVA"); // String은 Number의 자손이 아니기때문에 에러
  }
}
```

❓ 제너릭이 모냐
* 클래스 내부에서 지정하는 것이 아닌 외부에서 사용자에 의해 지정되는 것
❓ 제너릭이 실사용 예제