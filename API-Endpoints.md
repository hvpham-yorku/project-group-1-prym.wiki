# API Endpoints

Base URL: `http://localhost:8080`

## Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register/buyer` | Register new buyer | No |
| POST | `/api/auth/register/seller` | Register new seller | No |
| POST | `/api/auth/login` | Login user | No |
| POST | `/api/auth/logout` | Logout user | Yes |
| GET | `/api/auth/me` | Get current user | Yes |
| GET | `/api/auth/farmlistingspage` | Lists farm listings | Yes but not yet implemented |
| GET | `/api/auth/farmlistingspage/farmlisting` | View the inividual farm listing's details | Yes but not yet implemented |

## Request/Response Examples

### Register Buyer

**Request:**
```json
POST /api/auth/register/buyer
{
  "email": "buyer@example.com",
  "password": "password123",
  "username": "johnbuyer",
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "416-555-1234",
  "profilePicture": "data:image/jpeg;base64,..."
}
```

**Response:**
```json
{
  "id": 1,
  "email": "buyer@example.com",
  "role": "BUYER",
  "username": "johnbuyer",
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "416-555-1234",
  "profilePicture": "data:image/webp;base64,..."
}
```

### Login

**Request:**
```json
POST /api/auth/login
{
  "email": "buyer@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "id": 1,
  "email": "buyer@example.com",
  "role": "BUYER",
  "username": "johnbuyer",
  "firstName": "John",
  "lastName": "Doe"
}
```

## Authentication

Authentication uses session cookies:
- On login/register, server sets `SESSION_ID` cookie
- Cookie is HTTP-only and lasts 7 days
- Frontend sends cookie automatically with `credentials: 'include'`