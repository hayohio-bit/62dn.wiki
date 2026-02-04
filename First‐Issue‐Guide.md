# 첫 이슈 시작하기

팀원으로서 첫 번째 작업을 시작하는 방법을 단계적으로 배워봅시다.

## 📝 준비사항

1. [[개발 환경 설정]](Dev-Environment-Setup) 완료
2. [[Git 워크플로우 가이드]](GIT_WORKFLOW_GUIDE) 숙지
3. IntelliJ IDEA 또는 VS Code 실행 준비

## 🔍 Step 1: 이슈 찾기

1. GitHub Issues 탭 열기
2. "good first issue" 또는 "help wanted" 라벨 확인
3. 팀장과 함께 이슈 검토하기
4. 본인이 작업할 이슈 선택

## 💻 Step 2: 브랜치 생성

```bash
# main 브랜치로 이동
git checkout main
git pull origin main

# 새로운 작업 브랜치 생성
git checkout -b feature/이슈-번호-짧은설명
# 예: git checkout -b feature/123-user-login
```

## 🛠️ Step 3: 코드 작성

- IDE에서 코드 변경
- 정기적으로 `git status` 확인
- 자주 커밋하기

## 📤 Step 4: 커밋 및 푸시

```bash
git add .
git commit -m "feat: 변경 사항 설명"
git push origin feature/123-user-login
```

## 🔄 Step 5: Pull Request 생성

1. GitHub에서 자동으로 나타나는 "Compare & pull request" 클릭
2. PR 제목과 설명 작성
3. [[PR 체크리스트]](PR-Checklist) 확인
4. PR 생성

## 👀 Step 6: 코드 리뷰

- 팀원의 피드백 대기
- [[코드 리뷰 가이드]](Code-Review-Guide) 참고
- 필요시 수정 후 재커밋

## ✅ Step 7: Merge

- 리뷰 승인 후 Merge 완료
- 로컬에서 main 브랜치로 돌아가기

```bash
git checkout main
git pull origin main
```

## 🎯 팁

- 작은 단위로 자주 커밋하기
- 명확한 커밋 메시지 작성
- 동료에게 물어보기를 두려워하지 않기

다음: [[Git 충돌 해결]](Git-Conflict-Resolution) 가이드