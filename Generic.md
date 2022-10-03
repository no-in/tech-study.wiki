## 📕Generic
### what is Generic?
* 데이터의 타입(data type)을 일반화
* 클래스나 메소드에서 사용할 내부 데이터 타입을 컴파일 시에 미리 지정하는 방법

### why is Generic?
* 컴파일 시 강한 타입 체크를 할 수 있다
* 형 변환(Type Casting)의 번거로움을 줄일 수 있다
* 비슷한 기능을 지원하는 경우 코드의 재사용성을 높일 수 있다

### Benefits of Generic?
* 클래스나 메소드 내부에서 사용되는 객체의 타입 안정성을 높일 수 있습니다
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
❓ 제한된 타입 파라미터