# API 통합 가이드

백엔드와 프론트엔드를 연동하는 방법을 설명합니다.

## 🔗 API 기본 URL

```javascript
// .env 파일
VITE_API_URL=http://localhost:8080
```

## 📊 Swagger UI

백엔드 API를 테스트하고 문서화하기:

http://localhost:8080/swagger-ui.html

## 📝 API 호출 예시

```javascript
// React 컴포넌트에서 API 호출
import axios from 'axios';

const api = axios.create({
 baseURL: import.meta.env.VITE_API_URL,
 timeout: 30000,
 headers: {
 'Content-Type': 'application/json'
 }
});

// GET 요청
const getUsers = async () => {
 try {
 const response = await api.get('/api/users');
 return response.data;
 } catch (error) {
 console.error('Error:', error);
 throw error;
 }
};
```

## 🔒 인증 토큰

```javascript
// JWT 토큰 추가
api.interceptors.request.use(
 config => {
 const token = localStorage.getItem('token');
 if (token) {
 config.headers.Authorization = `Bearer ${token}`;
 }
 return config;
 },
 error => Promise.reject(error)
);
```

관련 문서:
- [[API 명세]](API-Specification)
- [[보안 가이드]](Security-Guide)