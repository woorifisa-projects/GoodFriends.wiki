## Branch

기능 단위로 `Branch`를 생성합니다.
- Branch 이름에는 prefix로 `feature/*`를 붙입니다.
- 이슈에 생성한 번호를 기준으로 (`develop` 브랜치) **새로운 기능 개발** 할 때에는 `feature/{issue-number}-{title}` 으로 브랜치를 생성합니다.
  - **(`develop` 브랜치) 버그를 수정** 할 때에는 `fix/{issue-number}-{title}` 으로 브랜치를 생성합니다.
  - **(`main` 브랜치) 버그를 수정** 할 때에는 `hotfix/{issue-number}-{title}` 으로 브랜치를 생성합니다.

## Git Branch 전략

|브랜치 유형|설명|
|---|---|
|main|운영 브랜치, 개발 서버에서 완료한 기능을 메인 서버에 merge|
|develop| 개발 브랜치, 개발한 기능을 테스팅 서버에 merge|
|feature|develop 브랜치에서 새로운 기능을 개발하는 브랜치를 생성|
|fix|develop 브랜치에서 버그를 수정하는 브랜치를 생성|
|hotfix|main 브랜치에서 버그를 수정하는 브랜치를 생성|

## Commit

각 액션마다 하나의 `Commit`을 작성합니다.
- Commit 메시지는 작업 내용을 이해할 수 있도록 작성하며, `{유형}: {작업 내용}` 형식으로 작성합니다.

## Commit Convention 규칙

|작업 유형|작업 내용|
|---|---|
|feat|새로운 기능 추가|
|refactor| 기능 개선, 코드 리팩토링 |
|fix|버그 수정|
|style|코드 스타일 수정(세미 콜론, 코드 포맷팅)|
|docs|문서 추가, 수정|
|chore|개발 환경 추가, 수정|

