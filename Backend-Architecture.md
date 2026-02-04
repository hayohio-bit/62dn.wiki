# 백엔드 아키텍처

## Spring Boot 패키지 구조

```
com.petmatching
├── controller/     # REST API 컸트롤러
├── service/        # 비즈니스 로직
├── repository/     # 데이터베이스 접근
├── domain/         # Entity 모델
├── dto/            # 데이터 전송 객체
├── config/         # 설정 클래스
└── exception/      # 예외 처리
```

## 레이어드 아키텍처

### Controller Layer
- REST API 엔드포인트 정의
- 요청 및 응답 처리
- 유효성 검증

### Service Layer
- 비즈니스 로직 처리
- 트랜잭션 관리
- 도메인 간 조정

### Repository Layer
- JPA Repository 사용
- 데이터베이스 CRUD 조작

## 주요 기술 스택
- **Framework**: Spring Boot 3.4.2
- **ORM**: Spring Data JPA / Hibernate
- **Security**: Spring Security + JWT
- **Database**: MySQL 8.0+
- **Build Tool**: Gradle

## 보안
- JWT 기반 인증
- Password BCrypt 암호화
- CORS 설정

자세한 내용은 [Security Guide](./Security-Guide)를 참조하세요.