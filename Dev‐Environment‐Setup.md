# 개발 환경 설정

## 📋 시스템 요구사항

- **OS**: Windows / macOS / Linux (팀원 모두 동일 환경 추천)
- **IDE**: IntelliJ IDEA (Spring Boot 개발)
- **Git**: v2.40 이상

## 🔧 필수 설치 항목

### 1. Java JDK 21

**Windows/Mac 설치:**
```bash
# Homebrew (Mac)
brew install openjdk@21

# Windows: 다운로드
https://www.oracle.com/kr/java/technologies/downloads/#java21
```

**버전 확인:**
```bash
java -version
```

### 2. MySQL 8.0+

**설치:**
```bash
# Mac
brew install mysql@8.0

# Windows: MySQL Community Server 다운로드
https://dev.mysql.com/downloads/mysql/
```

**시작:**
```bash
# Mac
mysql.server start

# Windows: Services에서 MySQL80 시작
```

**기본 사용자 설정:**
```bash
mysql -u root -p
# 비밀번호 입력 (기본: 설치 시 설정)

# 데이터베이스 생성
CREATE DATABASE petmatch_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 3. Node.js 18+ (프론트엔드)

**설치:**
```bash
# Homebrew (Mac)
brew install node@18

# Windows: 다운로드
https://nodejs.org/
```

**버전 확인:**
```bash
node -v
npm -v
```

## 🛠️ 프로젝트 세팅

### 1. 저장소 Clone

```bash
git clone https://github.com/hayohio-bit/62dn-project-2026.git
cd 62dn-project-2026
```

### 2. 백엔드 설정

```bash
cd backend

# Gradle 빌드 (자동 다운로드)
./gradlew build

# 또는 명령어
gradle build
```

**application.yml 생성:**
```bash
cp src/main/resources/application-example.yml src/main/resources/application.yml
```

**application.yml 수정:**
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/petmatch_db
    username: root
    password: your_password  # 설정한 MySQL 비밀번호
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
```

### 3. 프론트엔드 설정

```bash
cd frontend

# 의존성 설치
npm install

# 환경 변수 설정
cp .env.example .env
```

**.env 파일 예시:**
```env
VITE_API_URL=http://localhost:8080
VITE_API_TIMEOUT=30000
```

## ✅ 설정 확인

### 백엔드 실행 테스트

```bash
cd backend

# IDE에서 Application.java 우클릭 → Run
# 또는 터미널에서:
./gradlew bootRun
```

**정상 확인:**
- http://localhost:8080 접속 가능
- MySQL 연결 성공 (콘솔에 에러 없음)

### 프론트엔드 실행 테스트

```bash
cd frontend

npm run dev
```

**정상 확인:**
- http://localhost:5173 접속 가능
- API 통신 성공

## 🚨 일반적인 문제 해결

| 문제 | 해결책 |
|-----|-------|
| MySQL 연결 실패 | MySQL 서비스 시작 확인, 비밀번호 검증 |
| Gradle 빌드 실패 | `~/.gradle` 폴더 삭제 후 재빌드 |
| npm 의존성 오류 | `npm cache clean --force` 후 `npm install` 재실행 |
| 포트 충돌 | 8080(백), 5173(프론트) 포트 사용 확인 |

## 📚 다음 단계

모든 설정이 완료되었다면:
1. [[Git 워크플로우 가이드]](GIT_WORKFLOW_GUIDE)로 진행하기
2. [[첫 이슈 시작하기]](First-Issue-Guide)로 실습 시작