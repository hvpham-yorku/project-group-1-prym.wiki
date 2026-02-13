# Packages & Source Files

## Backend Packages

| Package | Purpose | Key Files |
|---------|---------|-----------|
| `com.prym.backend` | Main application | `BackendApplication.java` |
| `com.prym.backend.config` | Security configuration | `SecurityConfig.java`, `SessionFilter.java` |
| `com.prym.backend.controller` | REST API endpoints | `AuthController.java` |
| `com.prym.backend.service` | Business logic | `AuthService.java`, `SessionService.java` |
| `com.prym.backend.repository` | Database access | `UserRepository.java`, `SessionRepository.java` |
| `com.prym.backend.model` | Entity classes | `User.java`, `Session.java`, `Item.java` |

## Frontend Structure

| Folder | Purpose | Key Files |
|--------|---------|-----------|
| `src/api` | Backend API calls | `auth.js` |
| `src/context` | State management | `AuthContext.jsx` |
| `src/pages` | Page components | `Login.jsx`, `BuyerDashboard.jsx`, etc. |
| `src/pages/auth` | Authentication pages | `Login.jsx`, `BuyerSignup.jsx`, `SellerSignup.jsx` |
| `src/assets` | Static data | `data.js` |

## Key Files Explained

### Backend

| File | Description |
|------|-------------|
| `User.java` | User entity with email, password, role, username, profile picture |
| `Session.java` | Session entity for authentication |
| `AuthController.java` | Handles `/api/auth/*` endpoints (register, login, logout) |
| `AuthService.java` | Password hashing, user registration, login validation |
| `SessionService.java` | Create, validate, delete sessions |
| `SecurityConfig.java` | CORS settings, route protection, security rules |
| `SessionFilter.java` | Validates session cookie on each request |

### Frontend

| File | Description |
|------|-------------|
| `App.jsx` | Main routing configuration |
| `AuthContext.jsx` | Global authentication state |
| `auth.js` | API functions (login, register, logout) |
| `Login.jsx` | Login page |
| `BuyerSignup.jsx` | Buyer registration with profile picture upload |
| `SellerSignup.jsx` | Seller registration with profile picture upload |
| `BuyerDashboard.jsx` | Buyer home page |
| `SellerDashboard.jsx` | Seller home page |