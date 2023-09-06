# REST API 규칙

1. URI 마지막에 슬래시(/)를 붙이지 않는다.
2. 관계를 나타내기 위해 슬래시(/)를 사용한다.
3. 하이픈(-)를 사용하며, 언더바(_)를 사용않는다.
4. 소문자를 선호하며 명사를 사용한다.
5. URI에 파일 확장자를 사용하지 않는다.
6. 복수형을 사용하기
7. 일부 URL가 겹치는 경우 동사를 허용한다. (CRUD 제외한 동사 허용)

# 공통
Controller 클래스 위에 `@RequestMapping(/api/{테이블명 복수형})` 추가한다.
- ex) 유저(사용자) 컨트롤러인 경우 `@RequestMapping(/api/users)`

# 사용자

## 인증/인가 API

> AuthController 클래스 위에 `@RequestMapping("/api/auth")` 추가한다.

로그인 요청을 조회하는 경우: @GetMapping `/{oauthProvider}/oauth-uri`

액세스 토큰과 리프레시 토큰을 발급하는 경우: @PostMapping `/{oauthProvider}/token`

리프레시 토큰을 이용하여 새로운 액세스 토큰을 발급하는 경우 @PostMapping `/token/access`

로그아웃 하는 경우: @GetMapping `/logout`

## 유저 API

> UserController 클래스 위에 `@RequestMapping(/api/users)` 추가한다.

본인을 조회하는 경우: @GetMapping `/find/me`

## 프로필 API

> ProfileController 클래스 위에 `@RequestMapping(/api/profiles)` 추가한다.

전체 프로필을 조회하는 경우: @Getmapping

본인 프로필을 조회하는 경우: @GetMapping `/me`

## 상품 API

> ProductController 클래스 위에 `@RequestMapping(/api/products)` 추가한다.

상품을 등록하는 경우: @PostMapping `/new`

기존 상품을 전체 조회하는 경우: @GetMapping `/view`

상품을 카테고리별로 조회하는 경우: @GetMapping `/view/category?procuductCategory={productCategory}`

상품을 제목으로 검색하는 경우: @GetMapping `/view/search?productCategory={productCategory}&keyword={keyword}`

기존 상품을 상세 조회하는 경우: @GetMapping `/view/{userId}`

수정할 상품을 조회하는 경우: @GetMapping `/edit/{productId}`

상품을 전체 수정하는 경우: @PutMapping `/edit/{productId}`

상품을 삭제하는 경우: @DeleteMapping `/remove/{productId}`

## 주문 API

> OrderController 클래스 위에 `@RequestMapping(/api/orders)` 추가한다.

주문을 등록하는 경우: @PostMapping `/new`

상품별 주문을 전체 조회하는 경우: @GetMapping `view/{productId}`

# 관리자

> AdminController 클래스 위에 `@RequestMapping(/api/admin)` 추가한다.

## 상품 관리 API

상품을 등록하는 경우: @PostMapping `/products/new`

상품을 전체 조회하는 경우: @GetMapping `/products/view`

상품을 제목으로 검색하는 경우: @GetMapping `/view/search?productCategory={productCategory}&keyword={keyword}`

상품을 상세 조회하는 경우: @GetMapping `/products/view/{productId}`

수정할 상품을 조회하는 경우: @GetMapping `/products/edit/{productId}`

상품을 수정하는 경우: @PutMapping `/products/edit/{productId}`

상품을 삭제하는 경우: @DeleteMapping `/products/remove/{productId}`