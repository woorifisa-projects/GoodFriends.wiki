## Git-flow 전략

`Git-flow`는 기본적으로 5가지의 브랜치를 사용하여 운영한다.

주요 브랜치 - `main`, `develop` <br/>
서브 브랜치 - `feature`, `release`, `hotfix`

## develop 브랜치

1. `Issues`에서 이슈 생성(작업 티켓) + `Milestone`과 연동시킨다. 
2. `develop`에서 해당 브런치 이슈를 생성한다.
   * [일반] 기능 추가: `feat/{이슈 번호}-{function name}` 
      * ex) `feat/3-google-login`
   * [예외] 출시 버전에서 발생한 버그 수정: `hotfix/{이슈 번호}-{urgent name}`
      * ex) `hotfix/5-google-login`
3. 작업 완료 후(commit -m "메시지" -> push origin {branch name}), `작업 브랜치` -> `develop`로 PR
4. Merge 하기 전에, **코드 리뷰** 진행(협업) -> 반영 사항을 수정하여 추가 commit 후 merge
   * Merge 종류는 `squash and merge`로 한다.

### Merge 담당자

- 해당 기능 개발의 `주요 담당자`가 최종 검토해서 Merge한다. (`Squash and Merge`)
  - ex) 로그인 & 회원가입: `박현민` / 프로필: `한윤서` / 상품: `복영빈`/ 특화기능: `문준용`

## develop 브랜치 -> main 브랜치

1. `develop` 브랜치에서 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)
2. 배포 가능한 상태가 되면, `develop` -> `master` 브랜치로 PR & Merge
   * commit message는 `Create a merge commit` 작성한다.
3. `release`에 작업 내역 관련하여 release 노트를 작성한다. (`master` 브랜치 기준)
4. 상용 환경에 `main` 브랜치로 배포하여 기능 동작을 확인한다. (FE 배포 방법, BE 배포 방법)

![‎git-flow](https://github.com/woorifisa-projects/2023-SUT/assets/83820185/7dc5ba5e-8dd1-40cb-a7f7-189a4ccbb963)