# REST API 규칙

1. URI 마지막에 슬래시(/)를 붙이지 않기
2. 관계를 나타내기 위해 슬래시(/)를 사용하기
3. 하이픈(-)를 사용하기
4. 언더바(_)를 사용하기
5. 소문자를 선호
6. URI에 파일 확장자를 사용하지 않기
7. 복수형을 사용하기


## 예시) 상품 api 기능 구현

Controller 클래스 위에 `@RequestMapping(/api/products)` 추가한다.

### 상품을 등록하는 경우
@PostMapping `/new/{userId}`

### 기존 상품을 전체 조회하는 경우
@GetMapping `/view`

### 기존 상품을 상세 조회하는 경우
@GetMapping `/view/{userId}`

### 수정할 상품을 조회하는 경우
@GetMapping `/edit/{productId}`

### 상품을 전체 수정하는 경우
@PutMapping `/edit/{productId}`

### 상품을 삭제하는 경우
@DeleteMapping `/{productId}`
