# 데이터베이스 스키마

프로젝트의 데이터베이스 구조와 ERD를 설명합니다.

## 📊 ERD 개요

주요 테이블:
- **users** - 사용자 정보
- **pets** - 반려동물 정보
- **adoptions** - 입양 신청
- **shelters** - 보호소 정보
- **matches** - AI 매칭 결과

## 🗃️ 주요 테이블

### users 테이블
```sql
CREATE TABLE users (
 id BIGINT PRIMARY KEY AUTO_INCREMENT,
 email VARCHAR(255) NOT NULL UNIQUE,
 password VARCHAR(255) NOT NULL,
 name VARCHAR(100) NOT NULL,
 phone VARCHAR(20),
 address TEXT,
 created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
 updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### pets 테이블
```sql
CREATE TABLE pets (
 id BIGINT PRIMARY KEY AUTO_INCREMENT,
 shelter_id BIGINT NOT NULL,
 name VARCHAR(100) NOT NULL,
 species VARCHAR(50) NOT NULL,
 breed VARCHAR(100),
 age INT,
 gender ENUM('MALE', 'FEMALE'),
 description TEXT,
 status ENUM('AVAILABLE', 'ADOPTED', 'PENDING'),
 created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
 FOREIGN KEY (shelter_id) REFERENCES shelters(id)
);
```

### adoptions 테이블
```sql
CREATE TABLE adoptions (
 id BIGINT PRIMARY KEY AUTO_INCREMENT,
 user_id BIGINT NOT NULL,
 pet_id BIGINT NOT NULL,
 status ENUM('PENDING', 'APPROVED', 'REJECTED'),
 application_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
 approval_date TIMESTAMP,
 FOREIGN KEY (user_id) REFERENCES users(id),
 FOREIGN KEY (pet_id) REFERENCES pets(id)
);
```

## 🔗 관계

- users 1 : N adoptions
- pets 1 : N adoptions
- shelters 1 : N pets
- users 1 : N matches
- pets 1 : N matches

관련: [[데이터베이스 세팅]](Database-Setup)