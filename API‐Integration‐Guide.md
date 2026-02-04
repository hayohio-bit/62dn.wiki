# API Integration Guide

## Backend-Frontend 연동

### Base URL
- Development: `http://localhost:8080/api`
- Production: `https://api.adoption-platform.com`

### Authentication
JWT Bearer Token:
```
Authorization: Bearer {token}
```

### Common Response Format
```json
{
  "success": true,
  "data": {},
  "message": "Success"
}
```

### Error Response
```json
{
  "success": false,
  "error": "ERROR_CODE",
  "message": "Error message"
}
```

### Swagger Documentation
http://localhost:8080/swagger-ui.html