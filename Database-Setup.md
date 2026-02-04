# 데이터베이스 세팅

## 데이터베이스 생성

### 1. MySQL 접속
```bash
mysql -u root -p
```

### 2. 데이터베이스 생성
```sql
CREATE DATABASE DN_Platform 
  CHARACTER SET utf8mb4 
  COLLATE utf8mb4_unicode_ci;
  
USE DN_Platform;
```

### 3. 사용자 생성 및 권한 부여
```sql
CREATE USER 'petuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON petmatching.* TO 'petuser'@'localhost';
FLUSH PRIVILEGES;
```

---

## 마이그레이션 및 초기 설정

### 1. 테이블 자동 생성 (Hibernate)
- Spring Boot 실행 시 `spring.jpa.hibernate.ddl-auto=update` 설정으로 자동 생성

### 2. 테스트 데이터 삽입
```sql
-- 샘플 사용자 데이터
INSERT INTO users (email, password, name, role, created_at) 
VALUES ('user@example.com', 'hashed_password', 'User Name', 'USER', NOW());

-- 샘플 동물 데이터
INSERT INTO animals (species, name, age, gender, status, created_at)
VALUES ('DOG', 'Buddy', 2, 'MALE', 'AVAILABLE', NOW());
```

---

## 백업 및 복구

### 백업
```bash
mysqldump -u petuser -p petmatching > backup.sql
```

### 복구
```bash
mysql -u petuser -p petmatching < backup.sql
```

---

## 개발 환경 설정

`.env` 파일의 데이터베이스 설정을 확인하세요:
```env
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/DN_Platform
SPRING_DATASOURCE_USERNAME=petuser
SPRING_DATASOURCE_PASSWORD=password
SPRING_JPA_HIBERNATE_DDL_AUTO=update
```

---

## 데이터 확인
```sql
-- 모든 테이블 조회
SHOW TABLES;

-- 특정 테이블 구조 확인
DESC users;
DESC animals;

-- 데이터 확인
SELECT * FROM users;
SELECT * FROM animals;
```

> 자세한 스키마는 [Database Schema](./Database-Schema) 페이지를 참고하세요.