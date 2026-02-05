# API Integration Guide

## Backend-Frontend Integration

### Base URL

- **Development**: `http://localhost:8080/api`
- **Production**: `https://api.adoption-platform.com`

### Frontend Development Server
- `http://localhost:5173`

## Authentication

### JWT Bearer Token

```
Authorization: Bearer {token}
```

## Common Response Format

```json
{
  "success": true,
  "data": {},
  "message": "Success"
}
```

## Error Response

```json
{
  "success": false,
  "error": "ERROR_CODE",
  "message": "Error message"
}
```

## Swagger Documentation

- [http://localhost:8080/api/swagger-ui.html](http://localhost:8080/api/swagger-ui.html)

## REST API Endpoints

### Authentication
- POST /api/auth/signup
- POST /api/auth/login
- GET /api/auth/me

### Animals
- GET /api/animals
- GET /api/animals/{id}
- POST /api/animals

### Matching
- GET /api/matchings
- POST /api/matchings
- PUT /api/matchings/{id}/approve

## CORS Configuration

- Spring Boot application has CORS configuration enabled