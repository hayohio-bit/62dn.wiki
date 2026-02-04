# 에러 코드 사전

백엔드 API 에러 코드 정의 및 해결책입니다.

## 📊 HTTP Status Code

### 2xx 성공
- **200 OK**: 요청 성공
- **201 Created**: 리소스 생성 성공
- **204 No Content**: 성공했으나 반환할 내용 없음

### 4xx 클라이언트 오류
- **400 Bad Request**: 잘못된 요청
- **401 Unauthorized**: 인증 필요
- **403 Forbidden**: 권한 없음
- **404 Not Found**: 리소스를 찾을 수 없음
- **409 Conflict**: 충돌 발생

### 5xx 서버 오류
- **500 Internal Server Error**: 서버 내부 오류
- **503 Service Unavailable**: 서비스 사용 불가

## 📦 커스텀 에러 코드

### USER (1000-1999)

| 코드 | 메시지 | 해결책 |
|------|--------|-------|
| 1001 | USER_NOT_FOUND | 사용자 ID 확인 |
| 1002 | DUPLICATE_EMAIL | 다른 이메일 사용 |
| 1003 | INVALID_PASSWORD | 비밀번호 확인 |
| 1004 | UNAUTHORIZED_ACCESS | 로그인 필요 |

### PET (2000-2999)

| 코드 | 메시지 | 해결책 |
|------|--------|-------|
| 2001 | PET_NOT_FOUND | 반려동물 ID 확인 |
| 2002 | PET_ALREADY_ADOPTED | 이미 입양된 반려동물 |
| 2003 | INVALID_PET_STATUS | 상태 값 확인 |

### ADOPTION (3000-3999)

| 코드 | 메시지 | 해결책 |
|------|--------|-------|
| 3001 | ADOPTION_NOT_FOUND | 신청 ID 확인 |
| 3002 | DUPLICATE_ADOPTION | 중복 신청 불가 |
| 3003 | INVALID_ADOPTION_STATUS | 상태 확인 |

## 🛡️ 에러 응답 형식

```json
{
 "status": 404,
 "errorCode": "USER_1001",
 "message": "User not found",
 "timestamp": "2026-02-04T16:30:00",
 "path": "/api/users/999"
}
```

## 📝 예시

### 사용자 없음
```http
GET /api/users/999

Response: 404 Not Found
{
 "errorCode": "USER_1001",
 "message": "User with id 999 not found"
}
```

### 중복 이메일
```http
POST /api/users
{
 "email": "exist@example.com"
}

Response: 409 Conflict
{
 "errorCode": "USER_1002",
 "message": "Email already exists"
}
```

## 🛠️ 디버깅

1. 에러 로그 확인
2. errorCode로 문서 검색
3. [[FAQ]](FAQ) 참고
4. 해결 안 되면 팀에 문의

관련: [[API 명세]](API-Specification)