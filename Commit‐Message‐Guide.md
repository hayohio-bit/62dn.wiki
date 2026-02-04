# 커밋 메시지 가이드

Conventional Commits 표준을 따르는 커밋 메시지 작성법입니다.

## 📝 기본 형식

```
<타입>(<범위>): <제목>

[본문]

[푸터]
```

## 🏷️ 주요 타입

| 타입 | 설명 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | `feat(user): add login API` |
| `fix` | 버그 수정 | `fix(auth): handle null token` |
| `docs` | 문서 변경 | `docs(readme): update setup guide` |
| `style` | 코드 포매팅 | `style: format with prettier` |
| `refactor` | 리팩토링 | `refactor(service): simplify logic` |
| `test` | 테스트 코드 | `test(user): add unit tests` |
| `chore` | 빌드/패키지 업데이트 | `chore: update dependencies` |

## ✅ 좋은 예시

```bash
feat(user): add profile image upload

Implement multipart file upload for user profiles
Support jpeg, png formats up to 5MB

Issue: #42
```

```bash
fix(api): handle 404 error on pet details

Added null check and error handling

Fixes #108
```

## ❌ 피할 예시

```bash
update code  # 타입과 범위 누락
Fixed bug  # 소문자로 시작
feat: add new feature.  # 마침표 사용
```

## 📌 규칙

1. 제목은 50자 이내
2. 명령형으로 작성 ("add" not "added")
3. 본문은 72자에서 줄바꿈
4. Breaking changes는 BREAKING CHANGE: 로 표시

관련 문서:
- [[Git 워크플로우 가이드]](GIT_WORKFLOW_GUIDE)
- [[PR 체크리스트]](PR-Checklist)