# 프론트엔드 컨벤션

> 작성자: `한윤서`

## [타입 정의]

- 타입정의는 interface
- 변수 하나의 타입이거나 interface로 정의하기 어려운 경우에는 type로 정의

## [명명규칙]

- 변수/함수/폴더: 카멜케이스 ex)myCar
- html 요소: 케밥케이스 ex) my-car
- 파일: 파스칼케이스 ex) MyCar
- 함수명은 동사 + 명사 or 동사
- const로 선언
- const로 선언할 수 없는 경우에만 let
- var는 무조건 금지!

## [연산자]

- 단항연산자는 띄어쓰기 X
- 단항연산자 외 모든 연산자는 띄어쓰기로 구분
- 동등비교: `===` `!==`

## [문자열]

- 작은따옴표사용 `''`
- 문자열 내에 변수가 들어갈 경우 벡틱 ` `` ` 사용

## [배열]

- 배열 크기 늘릴시 인덱스로 접근 금지
- 리터럴로 생성
    
    ```jsx
    const arr = new Array(); // X
    const arr = []; // O
    ```
    

## [Object]

- 리터럴로 생성
    
    ```jsx
    const obj = new Object(); // X
    const obj = {}; // O
    ```
    
- key 값은 예약어 금지

## [함수]

- 화살표 함수로 작성
- default 매개변수는 마지막에 작성
    
    ```jsx
    const func = (a, b, c=0) => {}
    ```
    
- 이벤트 핸들러 메소드는 on + 이벤트 명
    
    ```jsx
    const onClick = () => ()
    ```
    
- 주석으로 간단한 함수 플로우 설명(props, emit 등 바로 파악하기 어려운 것들도 주석으로 표시)

## [그 외]

- 세미콜론으로 줄마침 표시
- 1탭 === 2스페이스
- 프로토타입조작 금지
    - 불가피한 상황은 사용

# Vue.js

- 순서: 템플릿 + 스크립트 + 스타일 순으로
- 축약할 수 있는 문법은 축약
- 스크립트 내 순서
    - import
    - props
    - 그외 스크립트
    - emit
    - watch, computed
- router 파일 내 import는 최상단에
    - 동적으로 import X

## Reference

- [에어비엔비 코드 컨벤션](https://github.com/tipjs/javascript-style-guide)
- [네이버 코드 컨벤션](https://github.com/naver/eslint-config-naver/blob/master/STYLE_GUIDE.md)