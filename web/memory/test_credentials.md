# Test Credentials - Azad Senior Secondary School

## Admin
- **Email**: admin@azadschool.edu
- **Password**: Admin@2026
- **Role**: admin

## Auth Endpoints
- POST /api/auth/login (body: {email, password}) - returns user + sets access_token cookie
- POST /api/auth/logout - clears cookie
- GET /api/auth/me - returns current user (protected)

## Admin URL
- /admin/login
