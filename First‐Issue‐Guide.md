# Your First Issue

## 첫 이슈 시작하기

### Step 1: 이슈 선택
1. GitHub Issues 탭에서 `good-first-issue` 레이블이 있는 이슈 선택
2. 이슈 내용 읽고 요구사항 파악

### Step 2: 개발 시작
```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-issue-name
```

### Step 3: 코드 작성
- 코딩 컨벤션 참조: [Coding-Convention](./Coding-Convention)
- 테스트 작성: [Testing-Guide](./Testing-Guide)

### Step 4: 커밋 & 푸시
```bash
git add .
git commit -m "feat(module): describe your changes"
git push origin feature/your-issue-name
```

### Step 5: Pull Request 생성
1. GitHub에서 PR 생성
2. PR 체크리스트 확인: [PR-Checklist](./PR-Checklist)
3. 리뷰 대기

### Step 6: 코드 리뷰 & 수정
- 리뷰어의 피드백 반영
- 참조: [Code-Review-Guide](./Code-Review-Guide)