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
│   ├── farm.js             # Farm listing operations
│   ├── groups.js           # Buyer group operations
│   └── seller.js           # Seller profile CRUD operations
├── components/             # Reusable UI components
│   ├── CowDiagram.jsx      # Interactive cow cut diagram
│   ├── EditAccountModal.jsx # Account editing modal
│   └── GroupCowDiagram.jsx # Cow diagram for group orders
├── context/                # React context for state management
│   └── AuthContext.jsx
├── pages/                  # Page components
│   ├── auth/
│   │   ├── Login.jsx
│   │   ├── BuyerSignup.jsx
│   │   └── SellerSignup.jsx
│   ├── BrowseGroupsPage.jsx
│   ├── BuyerDashboard.jsx
│   ├── BuyerProfile.jsx
│   ├── BuyerProfileSetup.jsx
│   ├── CreateGroupPage.jsx
│   ├── FarmListing.jsx
│   ├── FarmListingsPage.jsx
│   ├── GroupDetailPage.jsx
│   ├── SellerDashboard.jsx
│   └── SellerProfileSetup.jsx
├── assets/                 # Static assets
│   └── data.js             # Mock data
├── App.jsx                 # Main app with routing
└── main.jsx                # Entry point
```
## Backend Architecture
```
backend/src/main/java/com/prym/backend/
├── config/                 # Security & filter configuration
│   ├── BuyerDataInitializer.java
│   ├── SecurityConfig.java
│   ├── SessionFilter.java
│   └── SellerDataInitializer.java
├── controller/             # REST API endpoints
│   ├── AuthController.java
│   ├── BuyerController.java
│   ├── CertificationController.java
│   ├── CowController.java
│   ├── CowTypeController.java
│   ├── GroupController.java
│   └── SellerController.java
├── service/                # Business logic
│   ├── AuthService.java
│   ├── BuyerService.java
│   ├── CertificationService.java
│   ├── CowService.java
│   ├── CowTypeService.java
│   ├── GroupService.java
│   ├── SellerService.java
│   └── SessionService.java
├── repository/             # Database access (JPA)
│   ├── BuyerGroupMemberRepository.java
│   ├── BuyerGroupRepository.java
│   ├── BuyerMatchRepository.java
│   ├── BuyerRepository.java
│   ├── CertificationRepository.java
│   ├── CowCutRepository.java
│   ├── CowRepository.java
│   ├── CowTypeRepository.java
│   ├── SellerRepository.java
│   ├── SessionRepository.java
│   └── UserRepository.java
├── model/                  # Entity classes
│   ├── Buyer.java
│   ├── BuyerGroup.java
│   ├── BuyerGroupMember.java
│   ├── BuyerMatch.java
│   ├── Certification.java
│   ├── Cow.java
│   ├── CowCut.java
│   ├── CowType.java
│   ├── Item.java
│   ├── Seller.java
│   ├── Session.java
│   └── User.java
└── BackendApplication.java
```
## Data Flow
## Data Flow
1. User interacts with React frontend
2. Frontend calls API endpoints via `auth.js`, `buyer.js`, `seller.js`, `farm.js`, or `groups.js`
3. Backend controllers (`AuthController`, `BuyerController`, `SellerController`, `CowController`, `CowTypeController`, `CertificationController`, `GroupController`) receive requests
4. Services process business logic
5. Repositories interact with H2 database via JPA
6. Response returns through the layers

## Authentication Flow
1. User registers or logs in via `AuthController`
2. `SessionService` creates a session and sets `SESSION_ID` cookie
3. `SessionFilter` validates the cookie on protected routes
4. Controllers verify user authorization (userId matches session user)