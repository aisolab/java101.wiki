# Chapter01. Hello, Java!
## Java
### 특징
- `Java`는 처음부터 `OOP (Object Oriented Programming)`을 지원하는 language로 만들어졌다.  
  - `function`은 존재하지 않는다. 모두 `method` (`class`안에 정의된 `function`)
  
- ***"한 번만 작성하면, 어디서든 동작한다. (Write Once, Run Anywhere.)"***
- `JVM (Java Virtual Machine)`만 설치되면, 어느 운영체제이든, 어느 디바이스이든지 간에 동일하게 동작한다.
  - `JVM (Java Virtual Machine)`, `JRE (Java Runtime Environment)`, `JDK (Java Development Kit)`의 차이는 아래의 링크를 참고
    	- [JVM, JRE, JDK의 차이](https://wikidocs.net/257)
  
### 예제분석
```Java
public class HelloWorld {
    public static void main(String[] args){
        System.out.println("Hello World!");
    }
}
```
`Java`에서 `Hello World!`를 print하는 example만으로도 많은 것을 알 수 있다. 위의 예제 코드를 분석해보면

- `public class`: `HelloWorld`라는 이름의 `public class`를 생성한다.
  - `public`: 접근제어자로 ***"공개되어 있어 누구나 사용할 수 있다."***라는 의미, 다른 접근제어자로는 `private`, `protected` 등이 있다.
- `public static void main(String[] args)`: 누구나 접근할 수 있는 (`public`),  바로 실행할 수 있고 (`static`), return 값이 없으며 (`void`), `parameter`로 `args`라는 이름의 문자열 변수를 정의한다.
  - `main`: `class`안에 정의된 `method`의 이름으로, `Java` 프로그램을 실행하면 가장 먼저 `main`이라는 이름을 가진 `method`를 찾아서 실행하게된다. 아래의 세 개의 keyword와 같이 보통 나옴
    - `public`: 접근제어자로 ***"공개되어 있어 누구나 사용할 수 있다."***라는 의미, 다른 접근제어자로는 `private`, `protected` 등이 있다.
    - `static`: 해당 `method`를 바로 실행하게 만들어 줌, `main` method는 항상 가장 첫 번째로 실행되어야하기 때문에, `main`앞에는 `static`을 붙이게됨.
    - `void`: `method`의 return 값이 없음을 나타냄, return 값이 존재할 경우 그에 맞는 자료형을 쓴다. (eg. `int`, `double`, `char`, `boolean`)
- `System.out.println("Hello World!")`: `System`이라는 `class`의 `out`이라는 member가 가고 있는 `method`인 `println`을 사용하여 `"Hello World!"`를 출력