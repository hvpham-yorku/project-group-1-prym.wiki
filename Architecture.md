# System Architecture

## Overview

PRYM follows a 3-tier architecture:
```
┌──────────────────┐
│     Frontend     │
│  (React + Vite)  │
│   Port: 5173     │
└────────┬─────────┘
         │ HTTP/REST (JSON)
         ▼
┌──────────────────┐
│     Backend      │
│  (Spring Boot)   │
│   Port: 8080     │
└────────┬─────────┘
         │ JPA/Hibernate
         ▼
┌──────────────────┐
│    Database      │
│      (H2)        │
└──────────────────┘
```

## Frontend Architecture
```
uiserver/src/
├── api/            # API calls to backend
│   └── auth.js
├── context/        # React context for state management
│   └── AuthContext.jsx
├── pages/          # Page components
│   ├── auth/
│   │   ├── Login.jsx
│   │   ├── BuyerSignup.jsx
│   │   └── SellerSignup.jsx
│   ├── BuyerDashboard.jsx
│   ├── SellerDashboard.jsx
│   └── FarmListingsPage.jsx
├── App.jsx         # Main app with routing
└── main.jsx        # Entry point
```

## Backend Architecture
```
backend/src/main/java/com/prym/backend/
├── config/         # Security & filter configuration
│   ├── SecurityConfig.java
│   └── SessionFilter.java
├── controller/     # REST API endpoints
│   └── AuthController.java
├── service/        # Business logic
│   ├── AuthService.java
│   └── SessionService.java
├── repository/     # Database access (JPA)
│   ├── UserRepository.java
│   └── SessionRepository.java
├── model/          # Entity classes
│   ├── User.java
│   ├── Session.java
│   └── Item.java
└── BackendApplication.java
```

## Data Flow

1. User interacts with React frontend
2. Frontend calls API endpoints via `auth.js`
3. Backend `AuthController` receives request
4. `AuthService` processes business logic
5. `UserRepository` interacts with H2 database
6. Response returns through the layers