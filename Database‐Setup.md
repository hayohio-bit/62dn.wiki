# Database Setup

## 데이터베이스 초기화

### MySQL 연결
```bash
mysql -u root -p
```

### 데이터베이스 생성
```sql
CREATE DATABASE adoption_platform CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 사용자 생성
```sql
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'dev_password';
GRANT ALL PRIVILEGES ON adoption_platform.* TO 'dev_user'@'localhost';
FLUSH PRIVILEGES;
```

### 테이블 생성 (마이그레이션)
Spring Boot JPA가 자동으로 처리하거나, 초기 SQL 스크립트 실행

### 테스트 데이터 삽입
```sql
INSERT INTO users (name, email) VALUES ('Test User', 'test@test.com');
```

## 백업 및 복구
```bash
# 백업
mysqldump -u root -p adoption_platform > backup.sql

# 복구
mysql -u root -p adoption_platform < backup.sql
```