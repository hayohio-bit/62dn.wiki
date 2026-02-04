# Git 충돌 해결 가이드

Merge conflict를 해결하는 방법입니다.

## 🔍 충돌 확인

```bash
git status
# Unmerged paths를 확인
```

## 🔧 해결 방법

### Step 1: 충돌 파일 확인

충돌이 발생한 파일:
```
<<<<<<< HEAD
// 현재 브랜치의 코드
String name = "current";
=======
// 병합하려는 브랜치의 코드
String name = "incoming";
>>>>>>> feature/branch
```

### Step 2: 코드 수정

**원하는 버전 선택:**
```java
// 최종 결정
String name = "final";
```

### Step 3: 표시 제거

`<<<<<<<`, `=======`, `>>>>>>>` 모두 삭제하기

### Step 4: 저장 및 커밋

```bash
git add .
git commit -m "fix: resolve merge conflict"
git push origin feature/branch-name
```

## 🛠️ IDE에서 해결

### IntelliJ IDEA

1. 충돌 파일 우클릭
2. `Git` → `Resolve Conflicts`
3. 비주얼 머지 툴 사용
4. `Accept Yours` / `Accept Theirs` / `Merge` 선택

### VS Code

1. Source Control 패널에서 충돌 파일 클릭
2. `Accept Current Change` / `Accept Incoming Change` / `Accept Both` 버튼 사용
3. 저장 후 커밋

## ⚠️ 예방 팁

1. **자주 pull 받기:**
```bash
git checkout main
git pull origin main
git checkout feature/branch
git merge main
```

2. **작은 단위로 자주 커밋**

3. **팀원과 소통** - 같은 파일 작업 피하기

## 🚨 비상상황

### 병합 취소

```bash
git merge --abort
```

### 커밋 취소

```bash
# 직전 커밋으로 되돌리기 (주의!)
git reset --hard HEAD~1
```

관련: [[Git 워크플로우 가이드]](GIT_WORKFLOW_GUIDE)