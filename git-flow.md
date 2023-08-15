# 굿프렌즈팀의 Git-flow 전략

주요 브랜치 - `main`, `develop` <br/>
서브 브랜치 - `feature`, `hotfix`

## 작업을 진행할 때 지켜야 할 서로 간의 약속
> 우리 굿프렌즈팀은 다음과 같은 순서로 작업을 진행하기로 했습니다.

![git-flow-3](https://github.com/woorifisa-projects/GoodFriends/assets/83820185/656b2b19-7e0e-4dc6-824f-c3617ffa2f61)

### [feature-> develop]
- [1] Issues에서 새로운 이슈(작업 티켓)를 생성합니다.
  - 이때 Projects 부분에는 해당 프로젝트명을, Milestone 부분에는 해당 스프린트 주차를 선택하여 연동시킵니다.
- [2] 새로운 이슈 번호를 기준으로 브랜치를 생성합니다. ex) feature/11-register-used-product
- [3] 작업이 완료되면, develop 브랜치에 PR을 생성합니다.
- [4] Merge 하기 전에, 코드 리뷰를 진행합니다. 이때, 변경 사항이 있으면 추가 commit 작업을 진행합니다.
  - feature -> develop 일 경우, `squash and merge` 로 진행합니다.

### [develop -> main]
- [1] develop 브랜치에서 배포하여 기능 동작을 확인합니다. (FE 배포 방법, BE 배포 방법)
- [2] 정상적으로 기능 동작이 되면 develop -> main 으로 PR & Merge 작업을 진행합니다.
  - commit message는 `Create a merge commit` 으로 작성합니다.
  - develop -> `main`일 경우, `rebase and merge`로 진행합니다.
- [3] main에 배포할 작업 내역과 관련해서 release 노트를 작성합니다. (main 기준)
- [4] 상용 환경에 main 브랜치로 배포하여 기능 동작을 확인합니다. (FE 배포 방법, BE 배포 방법)
  - 기능 동작 확인하는 과정 중에 버그가 발생한다면, hotfix 브랜치를 생성하여 버그를 수정한 뒤 main에 PR&merge 합니다.