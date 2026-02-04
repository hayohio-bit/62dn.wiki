# 커밋 메시지 가이드

## Conventional Commits 표준

### 기본 형식
```
<type>(<scope>): <subject>

<body>

<footer>
```

## Type 종류

| Type | 설명 |
|------|------|
| **feat** | 새로운 기능 추가 |
| **fix** | 버그 수정 |
| **docs** | 문서 수정 |
| **style** | 코드 포매팅, 세미콜론 누락 등 |
| **refactor** | 재작성 (기능 변경 없음) |
| **test** | 테스트 코드 추가/수정 |
| **chore** | 빌드, 패키지 매니저 설정 |

## 예시

### 기본
```
feat(user): add user registration
```

### 상세
```
feat(animal): add animal search with filters

- 종, 나이, 지역별 필터링 기능 추가
- 페이지네이션 구현

Resolves: #123
```

### Breaking Change
```
feat(api)!: change user API endpoint

BREAKING CHANGE: /api/user endpoint changed to /api/users
```

## 규칙
1. **Subject**: 50자 이내, 명령문 사용
2. **Body**: 72자 이내로 줄 바꿈
3. **한글/영문 혼용 가능**
4. **Issue 번호 포함** (Resolves: #123)

자세한 내용은 [GIT_WORKFLOW_GUIDE](./GIT_WORKFLOW_GUIDE)를 참조하세요.