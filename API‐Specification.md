# API 명세

RESTful API 엔드포인트 명세서입니다.

## 🔗 Base URL

```
http://localhost:8080/api
```

## 🔐 인증

모든 API는 JWT 토큰을 사용합니다:
```
Authorization: Bearer <token>
```

## 👥 User API

### 사용자 조회
```http
GET /api/users/{id}
```

**Response:**
```json
{
 "id": 1,
 "email": "user@example.com",
 "name": "홍길동",
 "phone": "010-1234-5678"
}
```

### 사용자 등록
```http
POST /api/users
```

**Request Body:**
```json
{
 "email": "user@example.com",
 "password": "password123",
 "name": "홍길동"
}
```

## 🐶 Pet API

### 반려동물 목록
```http
GET /api/pets?page=0&size=20
```

**Query Parameters:**
- `page`: 페이지 번호 (default: 0)
- `size`: 페이지 크기 (default: 20)
- `species`: 종류 필터 (optional)
- `status`: 상태 필터 (optional)

**Response:**
```json
{
 "content": [
 {
 "id": 1,
 "name": "보듬이",
 "species": "DOG",
 "breed": "진도개",
 "age": 3,
 "status": "AVAILABLE"
 }
 ],
 "totalElements": 100,
 "totalPages": 5
}
```

### 반려동물 상세 조회
```http
GET /api/pets/{id}
```

## 📤 Adoption API

### 입양 신청
```http
POST /api/adoptions
```

**Request Body:**
```json
{
 "userId": 1,
 "petId": 5,
 "message": "입양 신청합니다"
}
```

## 🛠️ 에러 응답

```json
{
 "status": 404,
 "error": "Not Found",
 "message": "User not found",
 "timestamp": "2026-02-04T16:00:00"
}
```

관련: [[API 통합 가이드]](API-Integration-Guide)