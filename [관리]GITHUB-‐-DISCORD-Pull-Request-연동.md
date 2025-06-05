## Github Actions
### on 이벤트
Github Actions 에서는 on 이벤트로 특정한 상황일 때 작업들(jobs)을 동작하도록 할 수 있습니다.

```yml
on:
  pull_request: # PULL REQUEST 가 발생했을 때
    types: [opened, reopend, ready_for_review] # 열렸을 때, 다시 열렸을 때, 리뷰를 기다리는 중일 때
```

이번 How Do I Look 은 단순히 PR 이 발생하면 디스코드로 알림을 보내는 것이 목표였습니다.

그래서 [PR 열림, PR 재열림, 리뷰 대기] 이렇게 3가지 경우만 체크합니다.

### jobs
그리고 그 이벤트가 동작했을 때 작업할 목록을 작성합니다.

```yml
jobs:
  notify-discord: # 진행할 작업 이름을 지정
    runs-on: ubuntu-latest # GITHUB가 지원하는 리눅스 최신버전
```
