# 62dn 프로젝트 개요

**2분 안에 프로젝트 이해하기**

## 📋 프로젝트 소개

**62dn 프로젝트**는 풀스택 웹 애플리케이션 개발을 통해 팀 협업, 설계, 구현, 배포의 전체 개발 사이클을 학습하는 **실습 프로젝트**입니다.

### 프로젝트 목표
- ✅ **실무 기반 개발 경험**: Spring Boot + React를 활용한 풀스택 개발
- ✅ **팀 협업 문화**: Git 워크플로우, PR 리뷰, Conventional Commits 실습
- ✅ **소프트웨어 아키텍처**: RESTful API 설계, DB 스키마 모델링
- ✅ **DevOps 기초**: Docker, MySQL, 배포 프로세스 학습

---

## 🛠 기술 스택

### Backend
- **Framework**: Spring Boot 3.4.2
- **Language**: Java 21
- **Database**: MySQL 8.x with ConnectorJ
- **Security**: Spring Security + JWT (jjwt 0.12.5)
- **API Documentation**: SpringDoc OpenAPI + Swagger UI
- **Build Tool**: Gradle

### Frontend
- **Framework**: React 18.2
- **Language**: TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS, Framer Motion
- **State Management**: Zustand, React Query (TanStack Query)
- **HTTP Client**: Axios

### Infrastructure
- **Language Runtime**: JDK 21, Node.js 18
- **Database**: MySQL 8.x
- **Version Control**: Git + GitHub

---

## 📁 프로젝트 구조

```
62dn-project-2026/
├── backend/          # Spring Boot API 서버
│   ├── src/
│   ├── build.gradle
│   └── .env.example
├── frontend/         # React 클라이언트
│   ├── src/
│   ├── vite.config.ts
│   └── .env.example
├── docs/             # 문서 및 리소스
│   ├── sql.txt       # Database 스키마
│   └── GITWORKFLOW.md
└── README.md         # 프로젝트 시작 가이드
```

---

## 🚀 빠른 시작

### 1단계: 저장소 클론
```bash
git clone https://github.com/hayohio-bit/62dn-project-2026.git
cd 62dn-project-2026
```

### 2단계: 환경 설정

**Backend 설정** (`.env` 파일 생성)
```env
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
JWT_SECRET=your_jwt_secret_key_32chars_minimum
```

**Frontend 설정** (`.env` 파일 생성)
```env
VITE_API_BASE_URL=http://localhost:8080/api
VITE_MAP_API_KEY=your_map_api_key
```

### 3단계: 데이터베이스 초기화
- `docs/sql.txt`의 SQL 스크립트를 MySQL에서 실행
- 스키마: users, animals, shelters, adoptions, boards, donations, volunteers 등

### 4단계: 애플리케이션 실행

**Backend**
```bash
cd backend
./gradlew bootRun
# Swagger UI: http://localhost:8080/swagger-ui/index.html
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
# 접속: http://localhost:5173
```

---

## 📚 주요 문서

| 문서 | 설명 |
|------|------|
| [프로젝트 개요](https://github.com/hayohio-bit/62dn-project-2026/wiki/Project-Overview) | 2분 안에 프로젝트 이해하기 |
| [개발 환경 설정](https://github.com/hayohio-bit/62dn-project-2026/wiki/Dev-Environment-Setup) | JDK, MySQL, Node.js 세팅 가이드 |
| [Git 워크플로우 가이드](https://github.com/hayohio-bit/62dn-project-2026/wiki/GIT_WORKFLOW_GUIDE) | 브랜칭/커밋/PR 필수 규칙 ⭐ |
| [첫 이슈 시작하기](https://github.com/hayohio-bit/62dn-project-2026/wiki/First-Issue-Guide) | 실습으로 배우는 팀 협업 |

---

## 🎯 핵심 특징

### 1️⃣ **Conventional Commits** 표준화
```
feat(auth): JWT 로그인 기능 추가
fix(animal): null pointer exception 해결
docs(readme): 설치 가이드 업데이트
refactor(api): 헬퍼 함수 추출
chore(deps): Spring Boot 버전 업데이트
```

### 2️⃣ **GitHub Flow 워크플로우**
```
main (프로덕션)
├── feature/기능명
├── fix/버그명
└── hotfix/긴급수정
```
- 모든 변경사항은 브랜치에서 시작
- PR 리뷰 필수 (1명 이상 승인)
- CI/CD 체크 후 머지

### 3️⃣ **팀 협업 문화**
- CODEOWNERS: 특정 파일 변경 시 자동 리뷰어 지정
- PR 템플릿: 변경사항 명확하게 문서화
- 이슈 기반 작업: 백로그 → 이슈 → PR → 완료

---

## 💻 개발 환경 요구사항

| 도구 | 버전 |
|------|------|
| JDK | 21 |
| Node.js | 18 |
| MySQL | 8.x |
| Git | 최신 |

---

## 📖 다음 단계

1. **로컬 환경 설정**: [개발 환경 설정 가이드](https://github.com/hayohio-bit/62dn-project-2026/wiki/Dev-Environment-Setup) 참고
2. **Git 워크플로우 이해**: [Git 워크플로우 가이드](https://github.com/hayohio-bit/62dn-project-2026/wiki/GIT_WORKFLOW_GUIDE) 꼭 읽기 ⭐
3. **첫 이슈 도전**: [첫 이슈 시작하기](https://github.com/hayohio-bit/62dn-project-2026/wiki/First-Issue-Guide) 가이드 따라하기
4. **API 문서 확인**: 로컬에서 실행 후 `http://localhost:8080/swagger-ui/index.html` 접속

---

## 📞 문의 및 도움

- 🐛 **버그 리포트**: [GitHub Issues](https://github.com/hayohio-bit/62dn-project-2026/issues)
- 💬 **질문/토론**: [GitHub Discussions](https://github.com/hayohio-bit/62dn-project-2026/discussions)
- 👥 **팀 협업**: 팀 회의 또는 Slack에서 소통

---

**Happy Coding! 🚀**