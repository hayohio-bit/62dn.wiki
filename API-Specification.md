# API 명세

## RESTful API 엔드포인트

### 사용자 인증
| Method | Endpoint | 설명 | Auth |
|--------|----------|------|----- |
| POST | /api/auth/signup | 회원가입 | No |
| POST | /api/auth/login | 로그인 | No |
| GET | /api/auth/me | 내 정보 조회 | Yes |

### 동물 관리
| Method | Endpoint | 설명 | Auth |
|--------|----------|------|----- |
| GET | /api/animals | 목록 조회 | No |
| GET | /api/animals/{id} | 상세 조회 | No |
| POST | /api/animals | 등록 | Admin |
| PUT | /api/animals/{id} | 수정 | Admin |
| DELETE | /api/animals/{id} | 삭제 | Admin |

### 매칭
| Method | Endpoint | 설명 | Auth |
|--------|----------|------|----- |
| GET | /api/matchings | 내 매칭 목록 | Yes |
| POST | /api/matchings | 매칭 요청 | Yes |
| PUT | /api/matchings/{id}/approve | 승인 | Admin |

## 요청/응답 예시

### 회원가입
**Request**
```json
POST /api/auth/signup
{
  "email": "user@example.com",
  "password": "password123",
  "name": "이름"
}
```

**Response**
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "이름",
  "role": "USER"
}
```

## 에러 코드
자세한 내용은 [Error Code Reference](./Error-Code-Reference)를 참조하세요.