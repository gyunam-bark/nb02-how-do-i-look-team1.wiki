## Issue 생성
### 기본 템플릿
```md
### 시작날짜

2025-06-02

### 종료날짜

2025-06-20

---

### 할 일 내용

- [ ] 할 일 1
- [ ] 할 일 2

```

### 작성 후 Label 을 꼭 지정합니다.
<img src="https://github.com/user-attachments/assets/8e9a237d-529f-445a-ae36-aa5525d2065e" width="300"/>

### 진행도는 10 의 단위로 지정할 수 있습니다.
<img src="https://github.com/user-attachments/assets/ab6fb43d-7191-42e7-bb23-fd70824e39ef" width="100"/>


### 중요사항
1. **날짜**는 **반드시** yyyy.mm.dd 형태로 작성합니다.

## 브랜치 생성

### 잠깐!
브랜치 생성 전에 먼저 최신 dev pull 을 받고 진행합니다.

### 브랜치 명은 task-{이슈 ID} 규칙을 따릅니다.

```shell
git switch -c task-{issue number}
```

git 브랜치 생성 후 반드시 **git status** 명령어로 브랜치가 정상적으로 바뀌어 있는지 확인합니다.

```shell
git status
```

## PR 생성
[\[개발규칙\]PR 컨벤션](https://github.com/gyunam-bark/nb02-how-do-i-look-team1/wiki/%5B%EA%B0%9C%EB%B0%9C%EA%B7%9C%EC%B9%99%5DPR-%EC%BB%A8%EB%B2%A4%EC%85%98) 을 참고해주세요!

### 작성된 코드와 연관된 동료를 선정해서 PR 을 요청합니다.
연관된 동료가 없을 경우엔 무작위의 동료를 선정해도 됩니다! 

PR을 해주는 분은 꼼꼼히 코드를 읽고 각종 컨벤션을 지키는 지 혹은 코드에 대한 궁금한 부분이나 의견을 자유롭게 작성해주시면 됩니다.