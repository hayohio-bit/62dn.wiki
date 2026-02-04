# 브랜치 네이밍 규칙

Git 브랜치 이름을 일관되게 지는 방법입니다.

## 🎯 기본 원칙

```
<타입>/<이슈번호>-<간략한설명>
```

## 🏷️ 브랜치 타입

| 타입 | 설명 | 예시 |
|------|------|------|
| `feature/` | 새로운 기능 개발 | `feature/123-user-login` |
| `fix/` | 버그 수정 | `fix/456-validation-error` |
| `hotfix/` | 긴급 버그 수정 | `hotfix/789-critical-fix` |
| `refactor/` | 리팩토링 | `refactor/100-clean-code` |
| `docs/` | 문서 수정 | `docs/200-update-readme` |
| `test/` | 테스트 코드 | `test/300-unit-tests` |

## ✅ 좋은 예시

```bash
feature/42-user-profile-edit
fix/108-null-pointer-exception
hotfix/999-db-connection-error
```

## ❌ 피할 예시

```bash
my-feature  # 타입 누락
feature/user_profile  # 언더스코어 사용 (하이픈 사용)
feature/42  # 설명 누락
```

관련 문서: [[Git 워크플로우 가이드]](GIT_WORKFLOW_GUIDE)