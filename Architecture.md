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
├── api/                    # API calls to backend
│   ├── auth.js             # Login, register, logout, session validation
│   ├── buyer.js            # Buyer profile CRUD operations
│   └── seller.js           # Seller profile CRUD operations
├── context/                # React context for state management
│   └── AuthContext.jsx
├── pages/                  # Page components
│   ├── auth/
│   │   ├── Login.jsx
│   │   ├── BuyerSignup.jsx
│   │   └── SellerSignup.jsx
│   ├── BuyerDashboard.jsx
│   ├── BuyerProfile.jsx
│   ├── BuyerProfileSetup.jsx
│   ├── SellerDashboard.jsx
│   ├── SellerProfileSetup.jsx
│   ├── FarmListing.jsx
│   └── FarmListingsPage.jsx
├── assets/                 # Static assets
│   └── data.js             # Mock data
├── App.jsx                 # Main app with routing
└── main.jsx                # Entry point
```
## Backend Architecture
```
backend/src/main/java/com/prym/backend/
├── config/                 # Security & filter configuration
│   ├── SecurityConfig.java
│   ├── SessionFilter.java
│   └── SellerDataInitializer.java
├── controller/             # REST API endpoints
│   ├── AuthController.java
│   ├── BuyerController.java
│   └── SellerController.java
├── service/                # Business logic
│   ├── AuthService.java
│   ├── SessionService.java
│   ├── BuyerService.java
│   └── SellerService.java
├── repository/             # Database access (JPA)
│   ├── UserRepository.java
│   ├── SessionRepository.java
│   ├── BuyerRepository.java
│   └── SellerRepository.java
├── model/                  # Entity classes
│   ├── User.java
│   ├── Session.java
│   ├── Buyer.java
│   ├── Seller.java
│   └── Item.java
└── BackendApplication.java
```
## Data Flow
1. User interacts with React frontend
2. Frontend calls API endpoints via `auth.js`, `buyer.js`, or `seller.js`
3. Backend controllers (`AuthController`, `BuyerController`, `SellerController`) receive requests
4. Services (`AuthService`, `BuyerService`, `SellerService`) process business logic
5. Repositories interact with H2 database via JPA
6. Response returns through the layers

## Authentication Flow
1. User registers or logs in via `AuthController`
2. `SessionService` creates a session and sets `SESSION_ID` cookie
3. `SessionFilter` validates the cookie on protected routes
4. Controllers verify user authorization (userId matches session user)