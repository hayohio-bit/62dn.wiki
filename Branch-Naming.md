# 브랜치 네이밍 규칙

## 브랜치 명명 패턴

### Feature 브랜치
새로운 기능 개발
```
feature/기능명
feature/user-authentication
feature/animal-matching
```

### Fix 브랜치
버그 수정
```
fix/버그명
fix/login-error
fix/api-response-format
```

### Hotfix 브랜치
긴급 버그 수정 (Production)
```
hotfix/중대버그명
hotfix/security-vulnerability
```

### Refactor 브랜치
코드 리팩토링
```
refactor/개선내용
refactor/service-layer
```

## 명명 규칙
- **소문자** 사용
- **하이표(-)**로 단어 구분
- **간결하고 명확하게**
- 한글/영문 혼용 가능

## 예시
✅ **좋은 예시**
- `feature/user-profile`
- `fix/api-error-handling`
- `hotfix/security-patch`

❌ **나쁜 예시**
- `new_feature` (underbar 사용)
- `Fix-Bug` (대문자 사용)
- `test` (목적 불명확)

자세한 내용은 [GIT_WORKFLOW_GUIDE](./GIT_WORKFLOW_GUIDE)를 참조하세요.