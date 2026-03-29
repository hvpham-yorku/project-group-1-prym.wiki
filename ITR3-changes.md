# ITR3 changes
 
All changes made after the ITR2 tag (March 6, 2026).
 
---
 
## Backend — new features
 
### Rating system *(fully new)*
 
| File | Change |
|------|--------|
| `RatingService.java` | Generates one-time `PRYM-XXXXXX` codes, submits ratings with pessimistic locking to prevent race conditions, calculates running average stored on `Seller`, looks up farm ratings by username |
| `RatingController.java` | New controller — `POST /api/ratings/generate-code`, `POST /api/ratings/submit`, `GET /api/ratings/{sellerUsername}` |
| `Rating.java` | New entity — stores buyer → seller rating with score (1–5) and timestamp |
| `RatingCode.java` | New entity — one-time code with `used` flag, linked to the seller who generated it |
| `RatingRepository.java` | New repository |
| `RatingCodeRepository.java` | New repository |
| `SellerRepository.java` | New repository to support rating queries by username |
| `Seller.java` | Added `averageRating` and `totalRatings` fields (initialized to `0.0` / `0`) — updated in-place on each rating submission using a running average formula |
 
---
 
### WebSocket group chat *(fully new)*
 
| File | Change |
|------|--------|
| `WebSocketConfig.java` | New config — sets up STOMP broker at `/ws` with `/topic` broadcast prefix and `/app` message routing prefix, with SockJS fallback |
| `ChatController.java` | New controller — handles `@MessageMapping("/chat/{groupId}")`, validates sender is a group member, saves message to DB, broadcasts to `/topic/group/{groupId}` |
| `GroupMessage.java` | New entity — stores chat messages with group, sender, content, and timestamp |
| `GroupMessageRepository.java` | New repository with `findTop50ByGroupIdOrderBySentAtAsc` |
 
---
 
### Geographic location & distance *(fully new)*
 
| File | Change |
|------|--------|
| `ZipCodeUtil.java` | New utility (312 lines) — validates US/Canadian/international postal codes, normalizes format, geocodes via Zippopotam.us API with Nominatim fallback, detects country from postal code format |
| `DistanceUtil.java` | New utility — Haversine formula to calculate distance in km between two lat/lon coordinates |
| `User.java` | Added `zipCode`, `latitude`, `longitude`, `city`, `state`, `country` fields |
| `AuthService.java` | Updated registration and `updateUserInfo` to accept ZIP code, resolve coordinates and city/state/country via geocoding, store on the user |
 
---
 
### Group–seller association system *(fully new)*
 
| File | Change |
|------|--------|
| `GroupSellerAssociation.java` | New entity — models the relationship between a `BuyerGroup` and a `Seller` with a status field (`PENDING`, `ACCEPTED`, `REJECTED`) |
| `AssociationStatus.java` | New enum — `PENDING`, `ACCEPTED`, `REJECTED` |
| `GroupSellerAssociationRepository.java` | New repository — queries by group, by seller, and by group+seller pair |
| `AssociationService.java` | New service (349 lines) — handles request creation, accept/reject by seller, cancellation, and listing associations from both the group and seller perspectives |
| `AssociationController.java` | New controller (220 lines) — `POST /api/associations/request`, `PATCH /api/associations/{id}/accept`, `PATCH /api/associations/{id}/reject`, `DELETE /api/associations/{id}`, `GET /api/associations/group/{groupId}`, `GET /api/associations/seller/{sellerId}` |
 
---
 
### Group enhancements
 
| File | Change |
|------|--------|
| `GroupService.java` | Added `getMatchingFarms` (finds farms with perfect/partial certification match, sorts by distance), `getGroupByCode` (invite code lookup), `regenerateInviteCode` (creator only), `getGroup` (detailed view with members and cuts) |
| `GroupController.java` | Added `GET /groups/by-code/{code}`, `POST /groups/{groupId}/regenerate-code`, `GET /groups/{groupId}/matching-farms`, `GET /groups/{groupId}/messages` |
| `BuyerGroup.java` | Added `inviteCode` field (unique 8-char alphanumeric) |
 
---
 
### Saved farms
 
| File | Change |
|------|--------|
| `Buyer.java` | Added `savedFarms` (ManyToMany with Seller via `saved_farms` join table), `saveFarm()` and `removeSavedFarm()` helpers |
| `BuyerService.java` | Added `getSavedFarms`, `saveFarm`, `removeSavedFarm` |
| `BuyerController.java` | Added `GET /api/buyer/all`, `PATCH /api/buyer/all`, `DELETE /api/buyer/saved-farms` |
 
---
 
### Seller & certification updates
 
| File | Change |
|------|--------|
| `SellerService.java` | Added `getAllFarms()`, updated `updateSellerProfile` to accept `category` and `phoneNumber` |
| `SellerController.java` | Added `GET /api/seller/all`, `GET /api/seller/{sellerId}/cow-types` (public endpoint for buyers to browse a farm's cow types), `GET /api/seller/farm/{sellerId}` (dedicated single-farm endpoint replacing full-list-then-filter pattern) |
| `CertificationService.java` | Added `setCertifications` (full replace), improved error handling |
| `CertificationController.java` | Added `PUT /{userId}` for full certification replacement, added SELLER role check on add/delete/set, extracted `validateIsSeller` helper method to eliminate duplicated auth guard |
| `CertificationRepository.java` | Added `deleteBySellerId` with `@Modifying` |
 
---
 
### Exception handling redesign
 
| File | Change |
|------|--------|
| `ResourceNotFoundException.java` | New exception class — thrown when a requested entity does not exist (maps to HTTP 404) |
| `DuplicateEntityException.java` | New exception class — thrown when creating a duplicate entity (maps to HTTP 409) |
| `ValidationException.java` | New exception class — thrown when input fails business rule validation (maps to HTTP 400) |
| `GlobalExceptionHandler.java` | New `@ControllerAdvice` class — centrally maps each exception type to the correct HTTP status code, eliminating duplicated try-catch blocks in controllers |
| `BuyerService.java`, `RatingService.java`, `SellerService.java` | Updated to throw typed exceptions instead of generic `RuntimeException` |
 
---
 
### Auth & security updates
 
| File | Change |
|------|--------|
| `AuthController.java` | `PATCH /api/auth/user` now accepts `zipCode` and `profilePicture`; response now includes `zipCode`, `city`, `state`, `country`; fixed null-handling bug so profile pictures can be safely deleted |
| `SecurityConfig.java` | `/api/seller/all`, `GET /api/ratings/{username}`, and `/api/seller/farm/**` made public; `/ws/**` added for WebSocket access |
| `CowTypeService.java` | Minor additions to support public seller cow-type lookups |
 
---
 
### Data initializers
 
| File | Change |
|------|--------|
| `SellerDataInitializer.java` | Massively expanded — now seeds sellers with full profiles, certifications, cow types, cows with cuts, geographic coordinates, and ratings; removed redundant `category` field usage |
| `BuyerDataInitializer.java` | Updated — removed `quantity` field, added `zipCode` and geographic data |
| `GroupDataInitializer.java` | Fully new — seeds test buyer groups with invite codes, certifications, and members |
 
---
 
## Frontend — new pages
 
| File | Description |
|------|-------------|
| `SavedFarms.jsx` | New page — displays buyer's saved/bookmarked farms, allows removing farms, links to individual farm pages |
 
---
 
## Frontend — major page overhauls
 
### `GroupDetailPage.jsx`
- Added live group chat using STOMP/SockJS WebSocket
- Added matching farms panel with perfect match / partial match tabs and distance display
- Added invite code display with regenerate button (creator only)
- Added join-by-invite-code flow
- Added join group button visible to groupless buyers when viewing a group
- Added association panel — group can request to partner with a farm seller; displays pending/accepted/rejected status
- Cut selection now uses `GroupCowDiagram` with real-time conflict detection
 
### `SellerDashboard.jsx`
- Full seller profile editing (shop name, address, description, category)
- Certification management (add/remove from predefined `ALL_CERTS` constants list)
- Cow type management (create, view)
- Add cattle (create individual cows linked to a cow type)
- Rating code generation button with display modal
- Location display (city/state resolved from ZIP)
- Edit account modal integrated
- Association inbox — seller can view pending group association requests and accept or reject them
 
### `FarmListing.jsx`
- Displays full farm details — certifications, cow types with prices, description, category
- Shows farm ratings (average score, total ratings, individual rating list)
- Save/unsave farm button
- Remove saved farm directly from this page
 
### `FarmListingsPage.jsx`
- Fetches real seller data from `/api/seller/all`
- Displays certification badges per farm using shared `CertBadge` component
- Search bar filters by farm name, shop name, or address
- Certification filter panel
- Sort options (name A–Z, name Z–A, rating high–low, rating low–high) implemented via `SORT_COMPARATORS` lookup table
- Pagination (configurable page size)
- Links to individual farm listing pages
- Inline star rating display on each farm card
 
### `BuyerDashboard.jsx`
- Added join-by-invite-code input field
- Removed `quantity` field (deprecated)
- Location (city/state) displayed if ZIP is set
- Location prompt banner shown if no ZIP on file
- Pagination on groups list
 
---
 
## Frontend — new & updated API files
 
| File | Change |
|------|--------|
| `ratings.js` | New — `generateRatingCode`, `submitRating`, `getFarmRatings` |
| `seller.js` | New — `getSellerProfile`, `updateSellerProfile`, `getAllFarms`, `getCowTypes` |
| `association.js` | New — `requestAssociation`, `acceptAssociation`, `rejectAssociation`, `cancelAssociation`, `getGroupAssociations`, `getSellerAssociations` |
| `groups.js` | Updated — added `getGroupByCode`, `regenerateInviteCode`, `getMatchingFarms`, `getGroupMessages` |
| `farm.js` | Updated — `getFarmById` now calls the dedicated `/api/seller/farm/{id}` endpoint instead of fetching all farms and filtering client-side |
| `signUpValidation.js` | New — shared signup validation logic (password match/length, username length, phone regex, ZIP format) extracted from `BuyerSignup` and `SellerSignup` to eliminate duplication |
| `signUpStyles.js` | New — 136 lines of shared signup page styles extracted from `BuyerSignup` and `SellerSignup` to eliminate duplication |
 
---
 
## Frontend — new shared components
 
| File | Description |
|------|-------------|
| `CertBadge.jsx` | New shared component — renders a row of certification badges for a seller; extracted from `FarmListingsPage` and `SavedFarms` which previously duplicated the same inline JSX |
 
---
 
## Frontend — other changes
 
| File | Change |
|------|--------|
| `SellerProfileSetup.jsx` | Overhauled — now collects shop name, category, certifications, and ZIP code during signup |
| `BuyerSignup.jsx` | Added ZIP code field; validation and styles now use shared modules |
| `SellerSignup.jsx` | Added ZIP code field; validation and styles now use shared modules |
| `EditAccountModal.jsx` | Added ZIP code field and location display; fixed null-handling for profile picture deletion |
| `BrowseGroupsPage.jsx` | Added pagination |
| `App.jsx` | Added routes for `SavedFarms` and `FarmListing` |
| `certifications.js` | New constants file — shared list of all supported certification types, used by seller dashboard and signup |
| `BuyerProfileSetup.jsx` | Removed `quantity` field |
 
---
 
## Tests added
 
### New unit test files
 
| File | Tests | What's covered |
|------|-------|----------------|
| `SessionServiceTest.java` | 14 | UUID generation, session expiry, validation, deletion |
| `ZipCodeUtilTest.java` | 40 | Postal code validation (US/CA/UK), normalization, formatting, null guards |
| `RatingServiceTest.java` | 7 | Running average calculation, score validation, code uniqueness |
| `GroupServiceExtendedTest.java` | 22+ | `getGroupByCode`, `regenerateInviteCode`, `getMatchingFarms` (perfect/partial/distance sort), `saveCuts` edge cases |
| `AuthControllerExtendedTest.java` | 15 | `registerBuyer`, `registerSeller`, `updateUserInfo` with session and cookie checks |
| `RatingControllerTest.java` | 19+ | All rating endpoints with auth, forbidden, and error cases |
| `AssociationServiceTest.java` | 486 lines | Full association lifecycle: request, accept, reject, cancel, duplicate prevention, auth checks |
| `AssociationControllerTest.java` | 417 lines | All association endpoints with auth, forbidden, 404, and state-machine validation cases |
| `GroupControllerTest.java` | Expanded | Added tests for `getGroupByCode`, `regenerateInviteCode`, `getMatchingFarms` endpoints |
| `SellerServiceTest.java` | Expanded | Added tests for `getAllFarms`, cow type queries, association-related seller lookups |
 
### New integration test files
 
| File | Tests | What's covered |
|------|-------|----------------|
| `CowServiceIntegrationTest.java` | 15 | Cow creation generates exactly 22 cuts, all cut names/sides present, seller scoping, field persistence |
| `RatingServiceIntegrationTest.java` | 20+ | Full generate→submit flow, running averages, score boundaries, duplicate/used-code prevention |
| `SellerServiceIntegrationTest.java` | Updated | Fixed to match new seller profile structure |
 
### New system & customer journey test files
 
| File | What's covered |
|------|----------------|
| `SystemTestBase.java` | Shared base class for all system tests — sets up full Spring context with real DB |
| `AuthSystemTest.java` | End-to-end registration, login, session management, profile update flows |
| `BuyerSystemTest.java` | End-to-end buyer profile, saved farms, group join flows |
| `SellerSystemTest.java` | End-to-end seller profile, certifications, cow types, rating code generation |
| `RatingSystemTest.java` | End-to-end generate code → submit rating → verify average update |
| `GroupSystemTest.java` | End-to-end group creation, join by code, matching farms, association requests |
| `AssociationSystemTest.java` | End-to-end group→seller association request, accept, reject, cancel flows |
| `BuyerJourneyTest.java` | Customer-level journey: buyer signs up, browses farms, saves a farm, joins a group, rates a farm |
| `SellerJourneyTest.java` | Customer-level journey: seller signs up, creates profile, adds certifications and cow types, generates a rating code |
 
### Updated existing tests
- `AuthServiceTest`, `BuyerServiceTest`, `CertificationServiceTest`, `RegisterTest`, `BuyerControllerTest`, `SellerControllerTest` — updated to reflect removed `quantity` field, new ZIP/geo fields, and new constructor signatures
 
---
 
## Bug fixes
 
| Commit | Fix |
|--------|-----|
| `bdf2316` | Fixed profile picture deletion — users could not safely clear their profile picture; `AuthService` and `EditAccountModal` both had null-handling bugs that caused errors on deletion |
| `e71a966` | Fixed group deletion issue — deleting a group failed under certain conditions |
| `99fe923` | Fixed console-only errors in `FarmListing`, `FarmListingsPage`, `SavedFarms` — API errors were silently logged to the console instead of being surfaced to the user |
| `9f127db` | Fixed `.getUser().getProfilePicture()` being called on plain JSON objects in `FarmListingsPage` and `SavedFarms` — these are raw API responses, not User model instances |
| `5dde85c` | Added null guards on `shopName` and `averageRating` in farm listings to prevent render crashes on incomplete seller data |
| `cb926b0` | Fixed `getFarmById` loading the entire farm list to find one item — replaced with a dedicated single-farm backend endpoint |
| `4090ca4` | Fixed `CertificationController` auth guard returning HTTP 400 instead of 403, and fixed broken `validateSignUp` call in `BuyerSignup` |
 
---
 
## Code smell fixes
 
| Commit | Fix |
|--------|-----|
| `80792d3` | Removed redundant `category` field from `Seller` — duplicated information already in the `Certification` relationship |
| `cec52b3` | Extracted `CertBadge` component — same badge-rendering JSX was duplicated in `FarmListingsPage` and `SavedFarms` |
| `69d557e` | Extracted `ALL_CERTS` to shared constants file — certification list was hardcoded in both `SellerDashboard` and `SellerProfileSetup` |
| `1b7b196` | Replaced O(n) full-ratings DB fetch with O(1) running average formula in `RatingService` |
| `1e5ad9b` | Replaced 9-branch if-else sort chain with `SORT_COMPARATORS` lookup table in `FarmListingsPage` |
| `f0e0376` | Extracted shared `signUpValidation.js` — validation logic duplicated in `BuyerSignup` and `SellerSignup` |
| `620f493` | Extracted shared `signUpStyles.js` — 136 lines of styles duplicated in `BuyerSignup` and `SellerSignup` |
| `94c6e07` | Extracted `validateIsSeller` helper in `CertificationController` — same auth guard duplicated in three endpoints |
| `2878ba3` | Deleted local duplicate `getAllFarms` from `ratings.js` — function already existed in `farm.js` |
| `0df3b86` | Replaced generic `RuntimeException` throws with typed exception hierarchy and centralized `GlobalExceptionHandler` |
 
---
 
## Removed
 
| What | Where | Why |
|------|-------|-----|
| `quantity` field | `Buyer` entity, `BuyerService`, `BuyerController`, `BuyerDashboard`, `BuyerProfileSetup`, all related tests | Deemed unnecessary — removed entirely |
| `category` field | `Seller` entity, `SellerService`, `SellerController`, `SellerDataInitializer`, `SellerDashboard` | Redundant with the `Certification` relationship — caused inconsistent state |