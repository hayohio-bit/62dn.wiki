# API Specification

## RESTful API Endpoints

### Animals

- GET /api/animals - List all animals
- GET /api/animals/:id - Get animal details
- POST /api/animals - Create animal
- PUT /api/animals/:id - Update animal
- DELETE /api/animals/:id - Delete animal

### Adoptions

- GET /api/adoptions - List adoptions
- POST /api/adoptions - Create adoption request
- PUT /api/adoptions/:id - Update adoption status

### Authentication

- POST /api/auth/signup - User registration
- POST /api/auth/login - User login
- POST /api/auth/logout - User logout
- POST /api/auth/refresh - Refresh token

### Users

- GET /api/users/:id - Get user profile
- PUT /api/users/:id - Update user profile
- DELETE /api/users/:id - Delete user account

## Response Status Codes

- 200 OK - Successful request
- 201 Created - Resource created
- 400 Bad Request - Invalid input
- 401 Unauthorized - Authentication required
- 403 Forbidden - Access denied
- 404 Not Found - Resource not found
- 500 Internal Server Error - Server error