# System Architecture

## Overview

PRYM follows a 3-tier architecture:

```
┌──────────────────┐
│     Frontend     │
│  (React + Vite)  │
│   Port: 5173     │
└────────┬─────────┘
         │ HTTP/REST (JSON) + WebSocket (STOMP/SockJS)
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
│  (PostgreSQL)    │
│   Port: 5432     │
└──────────────────┘
```

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| Frontend | React + Vite | UI, routing, API calls |
| Backend | Spring Boot 4 + Java 17 | Business logic, REST API, authentication |
| Database | PostgreSQL 14+ | Persistent storage |
| Test DB | H2 (in-memory) | Unit tests — no PostgreSQL required |

---

## Frontend Architecture

```
uiserver/src/
├── api/                        # All HTTP calls to the backend
│   ├── auth.js                 # Login, register, logout, session check, update user
│   ├── buyer.js                # Buyer profile CRUD
│   ├── farm.js                 # Farm listings
│   ├── groups.js               # Group buying operations
│   ├── ratings.js              # Rating code generation and submission
│   └── seller.js               # Seller profile CRUD
├── components/                 # Reusable UI components
│   ├── CowDiagram.jsx          # Interactive cow cut diagram (solo buyer)
│   ├── GroupCowDiagram.jsx     # Cow diagram for group cut selection
│   └── EditAccountModal.jsx    # Edit account info modal
├── constants/
│   └── certifications.js       # Static list of supported certification types
├── context/
│   └── AuthContext.jsx         # Global auth state (current user, login/logout)
├── pages/
│   ├── auth/
│   │   ├── Login.jsx
│   │   ├── BuyerSignup.jsx
│   │   └── SellerSignup.jsx
│   ├── BuyerDashboard.jsx      # Buyer home — groups, profile summary
│   ├── BuyerProfile.jsx        # View/edit buyer profile
│   ├── BuyerProfileSetup.jsx   # Post-signup profile setup
│   ├── BrowseGroupsPage.jsx    # Browse available groups to join
│   ├── CreateGroupPage.jsx     # Create a new group
│   ├── GroupDetailPage.jsx     # Group details + cut selection + chat
│   ├── FarmListingsPage.jsx    # Browse all farm listings
│   ├── FarmListing.jsx         # Individual farm detail page
│   ├── SavedFarms.jsx          # Buyer's saved/bookmarked farms
│   ├── SellerDashboard.jsx     # Seller home — manage farm listing
│   └── SellerProfileSetup.jsx  # Post-signup seller profile setup
├── assets/
│   └── data.js                 # Static reference data (cut names, etc.)
├── App.jsx                     # Route definitions
└── main.jsx                    # Entry point
```

---

## Backend Architecture

```
backend/src/main/java/com/prym/backend/
├── config/
│   ├── SecurityConfig.java         # Role-based access control, CORS, session policy
│   ├── SessionFilter.java          # Validates SESSION_ID cookie before each request
│   ├── WebSocketConfig.java        # STOMP/SockJS WebSocket broker configuration
│   ├── BuyerDataInitializer.java   # Seeds default buyer accounts on startup
│   ├── SellerDataInitializer.java  # Seeds default seller accounts on startup
│   └── GroupDataInitializer.java   # Seeds default groups on startup
├── controller/                     # REST endpoints — input parsing, auth checks, HTTP responses
│   ├── AuthController.java         # /api/auth/**
│   ├── BuyerController.java        # /api/buyer/profile/** + saved farms
│   ├── GroupController.java        # /api/buyer/groups/**
│   ├── ChatController.java         # WebSocket — /app/chat/{groupId}
│   ├── SellerController.java       # /api/seller/profile/**, /api/seller/all, cow-types (public)
│   ├── CertificationController.java# /api/seller/certifications/**
│   ├── CowTypeController.java      # /api/seller/cow-types/**
│   ├── CowController.java          # /api/seller/cows/**
│   └── RatingController.java       # /api/ratings/**
├── service/                        # Business logic — validation, rules, orchestration
│   ├── AuthService.java
│   ├── SessionService.java
│   ├── BuyerService.java
│   ├── SellerService.java
│   ├── GroupService.java
│   ├── CertificationService.java
│   ├── CowTypeService.java
│   ├── CowService.java
│   └── RatingService.java
├── repository/                     # JPA interfaces — database access
│   ├── UserRepository.java
│   ├── SessionRepository.java
│   ├── BuyerRepository.java
│   ├── SellerRepository.java
│   ├── BuyerGroupRepository.java
│   ├── BuyerGroupMemberRepository.java
│   ├── BuyerMatchRepository.java
│   ├── GroupMessageRepository.java
│   ├── CertificationRepository.java
│   ├── CowTypeRepository.java
│   ├── CowRepository.java
│   ├── CowCutRepository.java
│   ├── RatingRepository.java
│   └── RatingCodeRepository.java
├── model/                          # JPA entity classes — map to database tables
│   ├── User.java
│   ├── Session.java
│   ├── Buyer.java
│   ├── Seller.java
│   ├── BuyerGroup.java
│   ├── BuyerGroupMember.java
│   ├── BuyerMatch.java
│   ├── GroupMessage.java
│   ├── Certification.java
│   ├── CowType.java
│   ├── Cow.java
│   ├── CowCut.java
│   ├── Rating.java
│   ├── RatingCode.java
│   └── Item.java
├── util/
│   ├── ZipCodeUtil.java            # Postal code validation, normalization, geocoding
│   └── DistanceUtil.java           # Haversine distance calculation between coordinates
└── BackendApplication.java
```

---

## Data Flow

A typical request goes through the following layers:

```
Browser
  │
  ├─ api/*.js           (frontend API layer — builds fetch requests)
  │
  ▼
AuthController /
BuyerController /        (parses request, checks session/auth, delegates to service)
SellerController / ...
  │
  ▼
AuthService /
BuyerService / ...       (business logic — validation, rules, orchestration)
  │
  ▼
UserRepository /
BuyerRepository / ...    (JPA — SQL queries against PostgreSQL)
  │
  ▼
PostgreSQL (prymdb)
```

---

## Authentication Flow

PRYM uses **cookie-based session authentication** — no JWTs.

```
1. User submits login or registration form
         │
         ▼
2. AuthController calls AuthService.login() or AuthService.register()
         │
         ▼
3. SessionService creates a Session record in the DB
   and sets a SESSION_ID cookie in the HTTP response
         │
         ▼
4. Browser sends SESSION_ID cookie with every subsequent request
         │
         ▼
5. SessionFilter (runs before every request) validates the cookie:
   - Looks up the session in the DB
   - Deletes expired sessions automatically
   - Loads the User and sets them in Spring's SecurityContext
         │
         ▼
6. SecurityConfig checks the user's role against the requested route:
   - /api/auth/**        → public
   - /api/buyer/**       → BUYER role only
   - /api/seller/all     → any authenticated user
   - /api/seller/**      → SELLER role only
   - /api/ratings/**     → any authenticated user (GET is public)
         │
         ▼
7. Controllers do a final check: session user ID must match
   the userId in the request (prevents cross-user data access)
```

---

## Security Configuration

| Route | Access |
|-------|--------|
| `/api/auth/**` | Public |
| `/api/buyer/**` | Authenticated — BUYER role only |
| `/api/seller/all` | Authenticated — any role |
| `/api/seller/**` | Authenticated — SELLER role only |
| `/api/ratings/{sellerUsername}` (GET) | Public |
| `/api/ratings/**` | Authenticated |
| `/ws/**` | Authenticated (STOMP principal required) |
| All other routes | Authenticated |
