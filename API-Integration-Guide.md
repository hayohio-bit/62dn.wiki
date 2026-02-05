# API 통합 가이드

## 백엔드 - 프론트엔드 연동

### 기본 설정
- Backend API: http://localhost:8080/api
- Frontend: http://localhost:5173

### Swagger UI
- http://localhost:8080/api/swagger-ui.html

## REST API 설계

### 인증
- POST /api/auth/signup
- POST /api/auth/login
- GET /api/auth/me

### 동물
- GET /api/animals
- GET /api/animals/{id}
- POST /api/animals

### 매칭
- GET /api/matchings
- POST /api/matchings
- PUT /api/matchings/{id}/approve

## JWT 인증

- Authorization 헤더에 Bearer 토큰을 전달한다.

## CORS 설정

- Spring Boot 애플리케이션에 CORS 설정이 되어 있습니다.