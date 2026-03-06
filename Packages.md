# Packages & Source Files

## Backend Packages

| Package | Purpose | Key Files |
|---------|---------|-----------|
| `com.prym.backend` | Main application | `BackendApplication.java` |
| `com.prym.backend.config` | Security configuration | `SecurityConfig.java`, `SessionFilter.java`, `BuyerDataInitializer.java`, `SellerDataInitializer.java` |
| `com.prym.backend.controller` | REST API endpoints | `AuthController.java`, `BuyerController.java`, `SellerController.java`, `CowController.java`, `CowTypeController.java`, `CertificationController.java`, `GroupController.java` |
| `com.prym.backend.service` | Business logic | `AuthService.java`, `SessionService.java`, `BuyerService.java`, `SellerService.java`, `CowService.java`, `CowTypeService.java`, `CertificationService.java`, `GroupService.java` |
| `com.prym.backend.repository` | Database access | `UserRepository.java`, `SessionRepository.java`, `BuyerRepository.java`, `SellerRepository.java`, `CowRepository.java`, `CowCutRepository.java`, `CowTypeRepository.java`, `CertificationRepository.java`, `BuyerGroupRepository.java`, `BuyerGroupMemberRepository.java`, `BuyerMatchRepository.java` |
| `com.prym.backend.model` | Entity classes | `User.java`, `Session.java`, `Buyer.java`, `Seller.java`, `Cow.java`, `CowCut.java`, `CowType.java`, `Certification.java`, `BuyerGroup.java`, `BuyerGroupMember.java`, `BuyerMatch.java`, `Item.java` |

## Frontend Structure

| Folder | Purpose | Key Files |
|--------|---------|-----------|
| `src/api` | Backend API calls | `auth.js`, `buyer.js`, `seller.js`, `farm.js`, `groups.js` |
| `src/components` | Reusable UI components | `CowDiagram.jsx`, `EditAccountModal.jsx`, `GroupCowDiagram.jsx` |
| `src/context` | State management | `AuthContext.jsx` |
| `src/pages` | Page components | `BuyerDashboard.jsx`, `SellerDashboard.jsx`, `BrowseGroupsPage.jsx`, `CreateGroupPage.jsx`, `GroupDetailPage.jsx`, etc. |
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
| `BuyerDataInitializer.java` | Seeds initial buyer data on startup |
| `SellerDataInitializer.java` | Seeds initial seller data on startup |
| `CowController.java` | Handles cow listing endpoints |
| `CowTypeController.java` | Handles cow type endpoints |
| `CertificationController.java` | Handles seller certification endpoints |
| `GroupController.java` | Handles buyer group endpoints |
| `Cow.java` | Cow entity |
| `CowCut.java` | Cow cut/portion entity |
| `CowType.java` | Cow type/breed entity |
| `Certification.java` | Seller certification entity |
| `BuyerGroup.java` | Buyer group entity |
| `BuyerGroupMember.java` | Group membership entity |
| `BuyerMatch.java` | Buyer-seller match entity |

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
| `CowDiagram.jsx` | Interactive diagram for selecting cow cuts |
| `GroupCowDiagram.jsx` | Cow diagram used within group orders |
| `EditAccountModal.jsx` | Modal for editing account details |
| `farm.js` | API functions for farm listings |
| `groups.js` | API functions for buyer groups |
| `BrowseGroupsPage.jsx` | Page for browsing available buyer groups |
| `CreateGroupPage.jsx` | Page for creating a new buyer group |
| `GroupDetailPage.jsx` | Page showing details of a specific group |