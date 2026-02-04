# API Specification

## RESTful API Endpoints

### Animals
- `GET /api/animals` - List all animals
- `GET /api/animals/:id` - Get animal details
- `POST /api/animals` - Create animal
- `PUT /api/animals/:id` - Update animal
- `DELETE /api/animals/:id` - Delete animal

### Adoptions
- `GET /api/adoptions` - List adoptions
- `POST /api/adoptions` - Create adoption request
- `PUT /api/adoptions/:id` - Update adoption status

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token

### Users
- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update profile

## Response Status Codes
- 200: OK
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 404: Not Found
- 500: Server Error