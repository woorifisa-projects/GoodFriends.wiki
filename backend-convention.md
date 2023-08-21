> 작성자: `문준용`,`박현민`, `복영빈`

# 일반

- 어노테이션은 클래스 혹은 메서드와 가장 관련된 것을 선언부와 가깝게 위치한다.
- DTO는 매개변수가 3개 이상일 경우 생성한다.

## 디렉터리 구조

- DDD 패턴 기반으로 도메인형(기능별 패키지 분리)
- 패키지 이름은 `소문자`로 구성하고, **단수**로 한다.

## 클래스, 인터페이스

- 클래스/인터페이스명은 `Pascal case`로 짓는다.
  - ex) public class Product()
- 클래스 선언부와 필드 사이에 `공백` 하나 추가한다.

## 변수, 함수(메소드)

- 메서드가 **한가지 일**만 담당하도록 구현한다.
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
    
# JPA

* 클래스 이름이 MySQL 예약어와 겹치면 매핑되는 테이블 이름은 **복수형**으로 지정한다.
  - ex) Entity Class 이름 = Member -> `@Table(name = "members")`
* 엔티티의 no-args constructor 는 protected 로 지정하고, 최상단에 선언
* `@Column` 어노테이션의 맨 마지막에 nullable 옵션 추가
* 쿼리 메서드는 [Jpa-Docs-Query-Methods](https://docs.spring.io/spring-data/jpa/docs/2.7.13/reference/html/#repositories.query-methods)를 참고하여 작성한다.
  - ex) findAllByLastNameLike에서 `LastName`은 변수명을 의미한다.

```java
@Repository
public interface OwnerRepository extends CrudRepository<Owner, Long> {

    // SQL에서 LIKE 연산자를 활용한 lastName 검색 기능
    // 쿼리 메서드 - 메서드의 이름만 규칙에 맞게 작성하면 그에 해당하는 SQL 쿼리가 작성됨
    List<Owner> findAllByLastNameLike(String lastName);
}
```


# 테스트

## 공통

* 테스트 메서드명은 한글로 작성한다.
  * 한글로 작성 시, 테스트 메소드의 `@DisplayName` 어노테이션을 생략한다.
* (**중요**) given, when, then 주석을 명시적으로 붙인다.
  * 나누기 곤란한 경우에는 given, when & then과 같이 `&`으로 합쳐서 작성한다.
```markdown
// given & when
// when & then
// given & when & then
```
* 예외 케이스에 대한 테스트 메서드 명은 `~하면 예외가 발생한다.` 같이 통일한다.
  * 메서드 명을 작성할 때, 띄어쓰는 경우 `_`으로 구분한다.
```java
@Test
void 회원의_email_형식이_맞지_않으면_예외가_발생한다.(final String email) {
      // given
      String name = "Moon Junyong";
      String profileImageUrl = "https://avatars.githubusercontent.com/u/83820185?v=4";
      Role role = Role.USER;

      // when & then
      assertThatThrownBy(() -> new Member(email, name, profileImageUrl, role))
          .isInstanceOf(InvalidMemberException.class)
          .hasMessage("이메일 형식이 올바르지 않습니다.");
    }
}
```
* 생성 로직에 대한 테스트 명은 `~ 생성한다.`로 통일한다.

```java
@Test
void 회원을_생성한다() {
    //given
    String email = "fancy.junyongmoon@gmail.com";
    String name = "Moon Junyong";
    String profileImageUrl = "https://avatars.githubusercontent.com/u/83820185?v=4";
    Role role = Role.USER;


    // when & then
    assertDoesNotThrow(() -> new Member(email, name, profileImageUrl, role));
}
```

## 인수 테스트

* **`시나리오` 기반의 문장형 테스트**를 작성한다. [참고자료](https://velog.io/@gudonghee2000/%EC%9D%BD%EA%B8%B0-%EC%A2%8B%EC%9D%80-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C%EB%8A%94-%EC%86%8C%EC%84%A4-%EA%B0%99%EC%A7%80-%EC%95%8A%EC%9D%84%EA%B9%8C)
* 테스트를 위한 Dto 객체는 TestClass의 필드로 선언한다.

## 통합 테스트

* 테스트의 given 데이터를 **문장형 테스트**로 작성한다.
* 테스트를 위한 Dto 객체는 TestClass의 필드로 선언한다.

# 참고 자료

- [구글 자바 코드 컨벤션](https://sihyung92.oopy.io/af26a1f6-b327-45a6-a72b-c6fcb754e219)
- [네이버 자바 코드 컨벤션](https://naver.github.io/hackday-conventions-java/)