# 🐶 62dn 프로젝트 Wiki

> **유기동물 입양/임보 매칭 플랫폼**

이 Wiki는 팀원이 프로젝트를 빠르게 이해하고, 개발 환경을 설정하며, 협업 규칙을 따를 수 있도록 돕는 중앙 문서입니다.

---

## 🚀 빠른 시작

처음이신가요? 아래 순서대로 진행하세요:

1. **[프로젝트 개요](Project-Overview)** - 2분 안에 프로젝트 이해하기
2. **[개발 환경 설정](Dev-Environment-Setup)** - JDK, MySQL, Node.js 세팅 가이드
3. **[Git 워크플로우 가이드](GIT_WORKFLOW_GUIDE)** - 브랜칭/커밋/PR 필수 규칙 ⭐
4. **[첫 이슈 시작하기](First-Issue-Guide)** - 실습으로 배우는 팀 협업

---

## 📖 주요 문서

### 🔧 개발 환경 & 설정
| 문서 | 설명 |
|------|------|
| [개발 환경 설정](Dev-Environment-Setup) | JDK 21, MySQL, Node.js 설치 및 .env 설정 |
| [데이터베이스 세팅](Database-Setup) | 로컬 DB 생성, 마이그레이션, 테스트 데이터 |
| [API 통합 가이드](API-Integration-Guide) | 백엔드-프론트엔드 연동, Swagger 사용법 |

### 🤝 협업 & Git
| 문서 | 설명 |
|------|------|
| [Git 워크플로우 가이드](GIT_WORKFLOW_GUIDE) | 브랜치 전략, 커밋 규칙, PR 프로세스 전체 |
| [브랜치 네이밍 규칙](Branch-Naming) | feature/fix/hotfix 작명법 |
| [커밋 메시지 가이드](Commit-Message-Guide) | Conventional Commits 표준 |
| [PR 체크리스트](PR-Checklist) | Pull Request 제출 전 필수 확인사항 |
| [코드 리뷰 가이드](Code-Review-Guide) | 효과적인 리뷰 요청 및 피드백 작성법 |

### 🏗️ 프로젝트 아키텍처
| 문서 | 설명 |
|------|------|
| [프로젝트 개요](Project-Overview) | 기획 의도, 주요 기능, 기술 스택 |
| [백엔드 아키텍처](Backend-Architecture) | Spring Boot 패키지 구조, 레이어 설계 |
| [프론트엔드 아키텍처](Frontend-Architecture) | React 컴포넌트 구조, 상태 관리 |
| [데이터베이스 스키마](Database-Schema) | ERD, 15개 테이블 명세 |
| [API 명세](API-Specification) | RESTful API 엔드포인트 설계 |

### 🎯 개발 가이드
| 문서 | 설명 |
|------|------|
| [코딩 컨벤션](Coding-Convention) | Java/TypeScript 코드 스타일, 네이밍 규칙 |
| [테스트 가이드](Testing-Guide) | 단위/통합 테스트 작성 방법 |
| [보안 가이드](Security-Guide) | JWT 인증, SQL Injection 방지 |
| [성능 최적화](Performance-Guide) | 쿼리 최적화, 번들 사이즈 관리 |

### 🆘 트러블슈팅 & FAQ
| 문서 | 설명 |
|------|------|
| [자주 묻는 질문(FAQ)](FAQ) | 환경 설정, Git 문제, 빌드 오류 해결 |
| [Git 충돌 해결](Git-Conflict-Resolution) | merge conflict 단계별 해결법 |
| [에러 코드 사전](Error-Code-Reference) | 백엔드 에러 코드 정의 및 해결책 |

---

## ⚡ 자주 사용하는 Git 명령어

```bash
# 1. 최신 main 코드 동기화
git checkout main && git pull origin main

# 2. 새 작업 브랜치 생성
git checkout -b feature/유저-프로필-수정

# 3. 변경사항 스테이징 및 커밋
git add .
git commit -m "feat(user): add profile image upload"

# 4. 원격 저장소에 푸시
git push origin feature/유저-프로필-수정

# 5. PR 생성 (GitHub 웹에서 진행)
```

---
더 자세한 명령어는 [Git 워크플로우 가이드](https://github.com/hayohio-bit/62dn-project-2026/wiki/GIT_WORKFLOW_GUIDE#33-%EC%9E%91%EC%97%85-%ED%9D%90%EB%A6%84-workflow) 참고
