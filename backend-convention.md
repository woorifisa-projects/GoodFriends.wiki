> 작성자: `박현민`, `복영빈`, `문준용`

# 일반

## 디렉터리 구조

- DDD 패턴 기반으로 도메인형(기능별 패키지 분리)
- 패키지 이름은 `소문자`로 구성하고, **단수**로 한다.

## 클래스, 인터페이스

- 클래스/인터페이스명은 `Pascal case`로 짓는다.
  - ex) public class Product()
- 어노테이션은 **클래스 혹은 메서드와 가장 관련된 것을 선언부와 가깝게 위치**한다.
- 클래스 선언부와 필드 사이에 `공백` 하나 추가한다.

## 변수, 함수(메소드)

- 변수 ,함수(메소드)명은 `Camel case`로 한다.
  - ex) public saveMember()
- 임시 변수는 tmp로 통일한다. , ex) String tmp
- 배열에서 대괄호는 타입 뒤에 선언한다.
  - ex) String[] names;
- 상수: 대문자로 작성하고 언더 스코어(_)로 구분한다.
  ```java
  public final int UNLIMITED = -1;
  public final String POSTAL_CODE_EXPRESSION = “POST”;
  ```
- **함수(또는 메서드)의 길이가 15라인**을 넘어가지 않도록 구현한다.
- indent(인덴트, 들여쓰기) **depth를 3**이 넘지 않도록 구현한다. 2까지만 허용한다.
  - 예를 들어, while문 안에 if문이 있으면 들여쓰기는 2이다.
  - 힌트: indent(인덴트, 들여쓰기) depth를 줄이는 좋은 방법은 함수(또는 메서드)를 분리하면 된다.
- Java **Enum**을 적용한다.
  - 예를 들어, 상품 카테고리를 Enum화 시킬 수 있다.

## 조건식, 연산자

- if, for 등 사용시 중괄호를 둔다.
    ```java
    if(조건식){
      func();
    } else{
      func1();
    }
    ```
- 연산자 사이사이에 공백을 추가한다.(a + a)
- 오버라이딩(상속받은 메소드)은 **최상단**에 모아놓는다.

## 라이브러리

- static import 에만 와일드 카드를 허용한다.
- import 할 시 비슷한 라이브러리들끼리 붙이고 아니면 한줄 띄운다.
    ```java
    import javax.~~
    import javax.~~
    
    import com.naver.~~
    import com.naver.~~
    
    import java.unit.~~
    import java.unit.~~
    ```
    

# 참고 자료

- [구글 자바 코드 컨벤션](https://sihyung92.oopy.io/af26a1f6-b327-45a6-a72b-c6fcb754e219)
- [네이버 자바 코드 컨벤션](https://naver.github.io/hackday-conventions-java/)