# Packages & Source Files

## Backend Packages

| Package | Purpose | Key Files |
|---------|---------|-----------|
| `com.prym.backend` | Main application | `BackendApplication.java` |
| `com.prym.backend.config` | Security & startup configuration | `SecurityConfig.java`, `SessionFilter.java`, `WebSocketConfig.java`, `BuyerDataInitializer.java`, `SellerDataInitializer.java`, `GroupDataInitializer.java` |
| `com.prym.backend.controller` | REST API endpoints | `AuthController.java`, `BuyerController.java`, `SellerController.java`, `CowController.java`, `CowTypeController.java`, `CertificationController.java`, `GroupController.java`, `ChatController.java`, `RatingController.java`, `AssociationController.java` |
| `com.prym.backend.service` | Business logic | `AuthService.java`, `SessionService.java`, `BuyerService.java`, `SellerService.java`, `CowService.java`, `CowTypeService.java`, `CertificationService.java`, `GroupService.java`, `RatingService.java`, `AssociationService.java` |
| `com.prym.backend.repository` | Database access | `UserRepository.java`, `SessionRepository.java`, `BuyerRepository.java`, `SellerRepository.java`, `CowRepository.java`, `CowCutRepository.java`, `CowTypeRepository.java`, `CertificationRepository.java`, `BuyerGroupRepository.java`, `BuyerGroupMemberRepository.java`, `BuyerMatchRepository.java`, `GroupMessageRepository.java`, `GroupSellerAssociationRepository.java`, `RatingRepository.java`, `RatingCodeRepository.java` |
| `com.prym.backend.model` | Entity classes | `User.java`, `Session.java`, `Buyer.java`, `Seller.java`, `Cow.java`, `CowCut.java`, `CowType.java`, `Certification.java`, `BuyerGroup.java`, `BuyerGroupMember.java`, `BuyerMatch.java`, `GroupMessage.java`, `GroupSellerAssociation.java`, `AssociationStatus.java`, `Rating.java`, `RatingCode.java`, `Item.java` |
| `com.prym.backend.exception` | Custom exceptions & global error handling | `ResourceNotFoundException.java`, `DuplicateEntityException.java`, `ValidationException.java`, `GlobalExceptionHandler.java` |
| `com.prym.backend.util` | Utility classes | `ZipCodeUtil.java`, `DistanceUtil.java` |

---

## Frontend Structure

| Folder | Purpose | Key Files |
|--------|---------|-----------|
| `src/api` | Backend API calls | `auth.js`, `buyer.js`, `seller.js`, `farm.js`, `groups.js`, `ratings.js`, `association.js`, `signUpValidation.js`, `signUpStyles.js` |
| `src/components` | Reusable UI components | `CowDiagram.jsx`, `GroupCowDiagram.jsx`, `CertBadge.jsx`, `EditAccountModal.jsx` |
| `src/constants` | Static reference data | `certifications.js` |
| `src/context` | State management | `AuthContext.jsx` |
| `src/pages` | Page components | `BuyerDashboard.jsx`, `SellerDashboard.jsx`, `BrowseGroupsPage.jsx`, `CreateGroupPage.jsx`, `GroupDetailPage.jsx`, `FarmListingsPage.jsx`, `FarmListing.jsx`, `SavedFarms.jsx`, `BuyerProfile.jsx`, `BuyerProfileSetup.jsx`, `SellerProfileSetup.jsx` |
| `src/pages/auth` | Authentication pages | `Login.jsx`, `BuyerSignup.jsx`, `SellerSignup.jsx` |
| `src/assets` | Static data | `data.js` |

---

## Key Files Explained

### Backend

| File | Description |
|------|-------------|
| `User.java` | User entity — email, password hash, role, username, zip/geo fields, profile picture |
| `Session.java` | Session entity — UUID session ID, expiry timestamp |
| `Buyer.java` | Buyer entity — preferred cuts, saved farms (many-to-many with Seller) |
| `Seller.java` | Seller entity — shop name, address, description, average rating, total ratings |
| `BuyerGroup.java` | Group buying group — name, invite code, certifications, associated seller |
| `BuyerGroupMember.java` | Group membership — claimed cuts per member |
| `GroupMessage.java` | Chat message within a group |
| `GroupSellerAssociation.java` | Association request between a buyer group and a seller — tracks status lifecycle |
| `AssociationStatus.java` | Enum — `PENDING`, `ACCEPTED`, `REJECTED`, `DISASSOCIATED` |
| `Rating.java` | Buyer-submitted rating — score 1–5, linked to seller and buyer |
| `RatingCode.java` | One-time rating code — `PRYM-XXXXXX` format, flipped to `used=true` after submission |
| `Cow.java` | Individual cow — name, weight, harvest date, status |
| `CowCut.java` | One of 22 cuts auto-generated per cow — cut name, side (LEFT/RIGHT), status |
| `CowType.java` | Cow breed/type template — breed, price per pound, available count |
| `Certification.java` | Seller certification — name enum, issuing body, expiry date |
| `BuyerMatch.java` | Buyer-to-cow match record |
| `ResourceNotFoundException.java` | Thrown when a requested entity does not exist — maps to HTTP 404 |
| `DuplicateEntityException.java` | Thrown on duplicate registration or unique constraint violations — maps to HTTP 409 |
| `ValidationException.java` | Thrown on invalid input — maps to HTTP 400 |
| `GlobalExceptionHandler.java` | `@ControllerAdvice` — centrally maps all typed exceptions to HTTP responses; eliminates try-catch blocks in controllers |
| `AuthController.java` | `/api/auth/**` — register, login, logout, me, update user |
| `AuthService.java` | Password hashing (BCrypt), registration, login validation |
| `SessionService.java` | Create, validate, and delete sessions |
| `GroupService.java` | Group creation, join/leave, cut selection, invite codes, farm matching |
| `AssociationService.java` | Association request lifecycle — send, accept, reject, disassociate |
| `AssociationController.java` | `/api/association/**` — group-to-seller association request endpoints |
| `RatingService.java` | Rating code generation, rating submission (atomic, pessimistic lock), farm rating lookup |
| `CowService.java` | Cow creation (auto-generates 22 cuts), cuts retrieval |
| `SecurityConfig.java` | CORS settings, route-level role protection |
| `SessionFilter.java` | Validates `SESSION_ID` cookie and populates Spring SecurityContext on every request |
| `WebSocketConfig.java` | Configures STOMP/SockJS broker at `/ws` |
| `ZipCodeUtil.java` | Postal code validation, normalization, geocoding via Zippopotam.us + Nominatim |
| `DistanceUtil.java` | Haversine formula — calculates distance in km between two lat/lon points |

### Frontend

| File | Description |
|------|-------------|
| `App.jsx` | Main routing configuration |
| `AuthContext.jsx` | Global authentication state (current user, login/logout helpers) |
| `auth.js` | API functions — login, register, logout, getCurrentUser, updateUserInfo |
| `groups.js` | API functions — create group, join, leave, get cuts, matching farms, messages |
| `ratings.js` | API functions — generate rating code, submit rating, get farm ratings |
| `farm.js` | API functions — farm listings, individual farm details |
| `association.js` | API functions — send association request, accept, reject, get status |
| `signUpValidation.js` | Shared signup form validation logic — used by both BuyerSignup and SellerSignup |
| `signUpStyles.js` | Shared signup form CSS styles — `getStyling(buttonColour)` parameterizes the one per-page difference |
| `Login.jsx` | Login page |
| `BuyerSignup.jsx` | Buyer registration with profile picture upload |
| `SellerSignup.jsx` | Seller registration with profile picture upload |
| `BuyerProfileSetup.jsx` | Post-signup buyer profile completion (location, preferences) |
| `SellerProfileSetup.jsx` | Post-signup seller profile completion (shop name, certifications, address) |
| `BuyerProfile.jsx` | Buyer profile view page |
| `BuyerDashboard.jsx` | Buyer home page — group management, saved farms, invite code join flow |
| `SellerDashboard.jsx` | Seller home page — manage farm, cow types, certifications, association inbox |
| `BrowseGroupsPage.jsx` | Browse available buyer groups to join |
| `CreateGroupPage.jsx` | Create a new buyer group with certification filters |
| `GroupDetailPage.jsx` | Group details — cut selection, matching farms, live chat, association panel |
| `FarmListingsPage.jsx` | Browse all farm listings with search, filters, and pagination |
| `FarmListing.jsx` | Individual farm detail page with cow types, certifications, and ratings |
| `SavedFarms.jsx` | Buyer's bookmarked/saved farms |
| `CowDiagram.jsx` | Interactive diagram for selecting cow cuts |
| `GroupCowDiagram.jsx` | Cow diagram used within group orders |
| `CertBadge.jsx` | Shared component — renders styled certification badges; eliminates duplicated badge JSX across pages |
| `EditAccountModal.jsx` | Modal for editing account details |
| `certifications.js` | Static list of supported certification types (`ALL_CERTS`) |
