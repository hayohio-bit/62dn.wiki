# Development Environment Setup

## 🖥️ 개발 환경 설정 가이드

### Prerequisites
- Windows 10 이상 또는 macOS 10.14 이상
- Git이 설치되어 있어야 함

## Java 21 설치

### Windows
1. [Oracle JDK 21](https://www.oracle.com/java/technologies/downloads/) 다운로드
2. 설치 실행 (기본 경로: `C:\Program Files\Java\jdk-21`)
3. 환경 변수 설정:
   - `JAVA_HOME`: `C:\Program Files\Java\jdk-21`
   - `PATH`에 `%JAVA_HOME%\bin` 추가

```bash
# 설치 확인
java -version
javac -version
```

### macOS
```bash
brew install openjdk@21
```

## MySQL 8.0 설치

### Windows
1. [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) 다운로드
2. MSI Installer 실행
3. MySQL Server 포트: 3306 (기본값)
4. MySQL 사용자: root

```bash
# 설치 확인
mysql --version
mysql -u root -p
```

### macOS
```bash
brew install mysql@8.0
brew services start mysql@8.0
```

## Node.js 20 LTS 설치

### Windows & macOS
1. [Node.js LTS](https://nodejs.org/) 다운로드
2. 설치 실행

```bash
# 설치 확인
node --version
npm --version
```

## IDE 설정

### IntelliJ IDEA
1. [Community Edition 다운로드](https://www.jetbrains.com/idea/)
2. Spring Boot 플러그인 설치
3. Lombok 플러그인 설치

### VS Code
```bash
# 권장 확장프로그램:
- Extension Pack for Java
- Spring Boot Extension Pack
- Prettier - Code formatter
- ES7+ React/Redux/React-Native snippets
```

## .env 파일 설정

프로젝트 루트에 `.env` 파일 생성:

```
# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=adoption_platform
DB_USER=root
DB_PASSWORD=your_password

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRATION=86400000

# AWS (Optional)
AWS_ACCESS_KEY=your_key
AWS_SECRET_KEY=your_secret
```

## 로컬 데이터베이스 생성

```bash
# MySQL 접속
mysql -u root -p

# 데이터베이스 생성
CREATE DATABASE adoption_platform;
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'dev_password';
GRANT ALL PRIVILEGES ON adoption_platform.* TO 'dev_user'@'localhost';
FLUSH PRIVILEGES;
```

## 프로젝트 초기화

```bash
# Backend
cd backend
./mvnw clean install

# Frontend
cd frontend
npm install
```

## 로컬 서버 실행

```bash
# Backend (터미널 1)
cd backend
./mvnw spring-boot:run

# Frontend (터미널 2)
cd frontend
npm run dev
```

Backend: http://localhost:8080
Frontend: http://localhost:5173
Swagger: http://localhost:8080/swagger-ui.html