# 백엔드 컨벤션

> 작성자: `박현민`, `복영빈`

## [변수,함수]

- 변수 ,함수(메소드) : 카멜케이스(대문자로 구분, 낙타)
- 하나의 선언문에는 하나의 변수만
- 임시 변수는 tmp로 통일 , ex) String tmp
- 상수: 대문자 + _(언더 스코어)

ex) 상수: 대문자 + _(언더 스코어)

```java
public final int UNLIMITED = -1;
public final String POSTAL_CODE_EXPRESSION = “POST”;
```

- 클래스/인터페이스 : 파스칼케이스  ,   ex) public class MyCar( )
- 테스트 클래스는 ~~Test   ex) searchNameTest
- 패키지 이름은 소문자로 구성
- 배열에서 대괄호는 타입 뒤에 선언  ex) String[] names;
- 대문자로 표기할 약어만 대문자로
    - 팀원들끼리 약속

---

## [조건식, 연산자]

- if, for 등 사용시 중괄호 필수
    
    ```java
    if(조건식){
      func();
    } else{
      func1();
    }
    ```
    
- 연산자 사이사이 공백(a + a)
- 단항연산자는 붙이기(a++)
- 오버라이딩(상속받은 메소드)은 최상단에 모아놓기

---

## [라이브러리]

- static import 에만 와일드 카드 허용
- import 할 시 비슷한 라이브러리(?)들끼리 붙이고 아니면 한줄 띄우기
    
    ```java
    import javax.~~
    import javax.~~
    
    import com.naver.~~
    import com.naver.~~
    
    import java.unit.~~
    import java.unit.~~
    ```
    

## 참고 자료

- [구글 자바 코드 컨벤션](https://sihyung92.oopy.io/af26a1f6-b327-45a6-a72b-c6fcb754e219)
- [네이버 자바 코드 컨벤션](https://naver.github.io/hackday-conventions-java/)