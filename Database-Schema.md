# 데이터베이스 스키마

## ERD (Entity Relationship Diagram)

프로젝트에는 총 15개의 테이블이 있습니다.

## 테이블 명세

### Users (사용자)
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 사용자 ID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 |
| password | VARCHAR(255) | NOT NULL | 해시된 비밀번호 |
| name | VARCHAR(100) | NOT NULL | 사용자명 |
| role | ENUM | NOT NULL | USER, ADMIN |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일 |
| updated_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP | 수정일 |

### Animals (동물)
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 동물 ID |
| species | VARCHAR(50) | NOT NULL | 동물 종류 (DOG, CAT, etc) |
| name | VARCHAR(100) | NOT NULL | 동물 이름 |
| age | INT | | 나이 |
| gender | ENUM | NOT NULL | MALE, FEMALE |
| status | ENUM | NOT NULL | AVAILABLE, ADOPTED |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 등록일 |

### Matchings (매칭)
| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 매칭 ID |
| user_id | BIGINT | FK | 사용자 ID |
| animal_id | BIGINT | FK | 동물 ID |
| score | DECIMAL(5,2) | | 매칭 점수 |
| status | ENUM | | PENDING, APPROVED, REJECTED |
| created_at | TIMESTAMP | | 생성일 |

## 인덱스
```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_animals_status ON animals(status);
CREATE INDEX idx_matchings_user ON matchings(user_id);
CREATE INDEX idx_matchings_animal ON matchings(animal_id);
```

## 관계도
- **Users** 1 : N **Matchings**
- **Animals** 1 : N **Matchings**