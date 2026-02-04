# 데이터베이스 세팅

프로젝트에서 사용할 MySQL 데이터베이스를 설정합니다.

## 📁 데이터베이스 생성

```sql
CREATE DATABASE petmatch_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE petmatch_db;
```

## 👤 사용자 계정 설정

```sql
-- 개발용 사용자 생성
CREATE USER 'petmatch_dev'@'localhost' IDENTIFIED BY 'dev_password';
GRANT ALL PRIVILEGES ON petmatch_db.* TO 'petmatch_dev'@'localhost';
FLUSH PRIVILEGES;
```

## 🛠️ 테이블 스키마

애플리케이션 실행 시 JPA가 자동으로 테이블을 생성합니다.

자세한 스키마는 [[데이터베이스 스키마]](Database-Schema) 문서를 참고하세요.

## 🧑 테스트 데이터 삽입

```bash
# backend 폴더로 이동
cd backend

# 테스트 데이터 SQL 파일 실행
mysql -u root -p petmatch_db < src/main/resources/data/test-data.sql
```

## ✅ 연결 확인

```bash
mysql -u root -p
USE petmatch_db;
SHOW TABLES;
```

## 🐛 트러블슈팅

| 문제 | 해결책 |
|-----|-------|
| 접속 거부 | MySQL 서비스 실행 상태 확인 |
| 인코딩 오류 | utf8mb4 설정 확인 |
| 권한 오류 | GRANT 명령어 재실행 |

관련 문서:
- [[개발 환경 설정]](Dev-Environment-Setup)
- [[데이터베이스 스키마]](Database-Schema)