# 개발 환경 설정

## 필수 환경

### JDK 21 설치

#### Windows
1. [Oracle JDK 21](https://www.oracle.com/java/technologies/downloads/) 다운로드
2. 설치 진행
3. 환경변수 설정
   - `JAVA_HOME` = JDK 설치 경로 (예: C:\Program Files\Java\jdk-21.0.1)
   - `Path`에 `%JAVA_HOME%\bin` 추가
4. 확인: `java -version`

#### macOS
```bash
brew install openjdk@21
# 또는
export JAVA_HOME=/usr/local/opt/openjdk@21
export PATH=$JAVA_HOME/bin:$PATH
```

#### Linux (Ubuntu)
```bash
sudo apt-get update
sudo apt-get install openjdk-21-jdk
```

---

## MySQL 8.0+ 설치

### Windows
1. [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) 다운로드
2. MSI Installer로 설치
3. MySQL Workbench 또는 Command Line Client로 접속 확인

### macOS
```bash
brew install mysql
brew services start mysql
```

### Linux (Ubuntu)
```bash
sudo apt-get install mysql-server
sudo mysql_secure_installation
```

### 데이터베이스 초기 설정
```sql
CREATE DATABASE petmatching CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'petuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON petmatching.* TO 'petuser'@'localhost';
FLUSH PRIVILEGES;
```

---

## Node.js 설치

### Windows & macOS
1. [Node.js LTS](https://nodejs.org/) 다운로드 및 설치
2. 확인: `node -v` & `npm -v`

### Linux (Ubuntu)
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

---

## Git 설정

### 설치 후 기본 설정
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.editor "your-editor"
```

---

## 환경 변수 설정 (.env)

프로젝트 루트에 `.env` 파일 생성:

```env
# Database
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/petmatching?useSSL=false&serverTimezone=UTC&characterEncoding=utf8
SPRING_DATASOURCE_USERNAME=petuser
SPRING_DATASOURCE_PASSWORD=password
SPRING_DATASOURCE_DRIVER_CLASS_NAME=com.mysql.cj.jdbc.Driver

# JPA
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.MySQL8Dialect
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_SHOW_SQL=false

# Server
SERVER_PORT=8080
SERVER_SERVLET_CONTEXT_PATH=/api

# JWT
JWT_SECRET=your-secret-key-here-min-256-bits
JWT_EXPIRATION=86400000
```

---

## IDE 설정

### IntelliJ IDEA
1. Community Edition 또는 Ultimate Edition 설치
2. JDK 21 설정 (File → Project Structure → Project SDK)
3. Gradle/Maven 플러그인 자동 인식

### VS Code (프론트엔드)
1. VS Code 설치
2. Extensions 설치:
   - ES7+ React/Redux/React-Native snippets
   - Tailwind CSS IntelliSense
   - TypeScript Vue Plugin
   - Prettier
   - ESLint

---

## 프로젝트 클론 및 초기화

### Backend
```bash
git clone https://github.com/hayohio-bit/62dn-project-2026.git
cd 62dn-project-2026
# IDE에서 열기
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

---

## 확인 체크리스트

- [ ] JDK 21 설치 및 확인 (`java -version`)
- [ ] MySQL 설치 및 데이터베이스 생성
- [ ] Node.js 설치 (`node -v`, `npm -v`)
- [ ] Git 설정 완료
- [ ] `.env` 파일 생성
- [ ] IDE 설정 완료
- [ ] 프로젝트 클론 완료

문제 발생 시 [FAQ](./FAQ) 또는 [Git 충돌 해결](./Git-Conflict-Resolution)을 참고하세요.