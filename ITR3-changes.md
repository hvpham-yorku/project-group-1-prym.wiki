# ITR3 changes

All changes made after the ITR2 tag (March 6, 2026).

---

## Backend — New Features

### Rating System *(fully new)*

| File | Change |
|------|--------|
| `RatingService.java` | Generates one-time `PRYM-XXXXXX` codes, submits ratings with pessimistic locking to prevent race conditions, calculates running average stored on `Seller`, looks up farm ratings by username |
| `RatingController.java` | New controller — `POST /api/ratings/generate-code`, `POST /api/ratings/submit`, `GET /api/ratings/{sellerUsername}` |
| `Rating.java` | New entity — stores buyer → seller rating with score (1–5) and timestamp |
| `RatingCode.java` | New entity — one-time code with `used` flag, linked to the seller who generated it |
| `RatingRepository.java` | New repository |
| `RatingCodeRepository.java` | New repository |
| `SellerRepository.java` | New repository to support rating queries |
| `Seller.java` | Added `averageRating` and `totalRatings` fields — updated in-place on each rating submission |

---

### WebSocket Group Chat *(fully new)*

| File | Change |
|------|--------|
| `WebSocketConfig.java` | New config — sets up STOMP broker at `/ws` with `/topic` broadcast prefix and `/app` message routing prefix, with SockJS fallback |
| `ChatController.java` | New controller — handles `@MessageMapping("/chat/{groupId}")`, validates sender is a group member, saves message to DB, broadcasts to `/topic/group/{groupId}` |
| `GroupMessage.java` | New entity — stores chat messages with group, sender, content, and timestamp |
| `GroupMessageRepository.java` | New repository with `findTop50ByGroupIdOrderBySentAtAsc` |

---

### Geographic Location & Distance *(fully new)*

| File | Change |
|------|--------|
| `ZipCodeUtil.java` | New utility (312 lines) — validates US/Canadian/international postal codes, normalizes format, geocodes via Zippopotam.us API with Nominatim fallback, detects country from postal code format |
| `DistanceUtil.java` | New utility — Haversine formula to calculate distance in km between two lat/lon coordinates |
| `User.java` | Added `zipCode`, `latitude`, `longitude`, `city`, `state`, `country` fields |
| `AuthService.java` | Updated registration and `updateUserInfo` to accept ZIP code, resolve coordinates and city/state/country via geocoding, store on the user |

---

### Group Enhancements

| File | Change |
|------|--------|
| `GroupService.java` | Added `getMatchingFarms` (finds farms with perfect/partial certification match, sorts by distance), `getGroupByCode` (invite code lookup), `regenerateInviteCode` (creator only), `getGroup` (detailed view with members and cuts) |
| `GroupController.java` | Added `GET /groups/by-code/{code}`, `POST /groups/{groupId}/regenerate-code`, `GET /groups/{groupId}/matching-farms`, `GET /groups/{groupId}/messages` |
| `BuyerGroup.java` | Added `inviteCode` field (unique 8-char alphanumeric) |

---

### Saved Farms

| File | Change |
|------|--------|
| `Buyer.java` | Added `savedFarms` (ManyToMany with Seller via `saved_farms` join table), `saveFarm()` and `removeSavedFarm()` helpers |
| `BuyerService.java` | Added `getSavedFarms`, `saveFarm`, `removeSavedFarm` |
| `BuyerController.java` | Added `GET /api/buyer/all`, `PATCH /api/buyer/all`, `DELETE /api/buyer/saved-farms` |

---

### Seller & Certification Updates

| File | Change |
|------|--------|
| `SellerService.java` | Added `getAllFarms()`, updated `updateSellerProfile` to accept `category` and `phoneNumber` |
| `SellerController.java` | Added `GET /api/seller/all`, `GET /api/seller/{sellerId}/cow-types` (public endpoint for buyers to browse a farm's cow types) |
| `CertificationService.java` | Added `setCertifications` (full replace), improved error handling |
| `CertificationController.java` | Added `PUT /{userId}` for full certification replacement, added SELLER role check on add/delete/set |
| `CertificationRepository.java` | Added `deleteBySellerId` with `@Modifying` |

---

### Auth & Security Updates

| File | Change |
|------|--------|
| `AuthController.java` | `PATCH /api/auth/user` now accepts `zipCode` and `profilePicture`; response now includes `zipCode`, `city`, `state`, `country` |
| `SecurityConfig.java` | `/api/seller/all` and `GET /api/ratings/{username}` made public; `/ws/**` added for WebSocket access |
| `CowTypeService.java` | Minor additions to support public seller cow-type lookups |

---

### Data Initializers

| File | Change |
|------|--------|
| `SellerDataInitializer.java` | Massively expanded — now seeds sellers with full profiles, certifications, cow types, cows with cuts, geographic coordinates, and ratings |
| `BuyerDataInitializer.java` | Updated — removed `quantity` field, added `zipCode` and geographic data |
| `GroupDataInitializer.java` | Fully new — seeds test buyer groups with invite codes, certifications, and members |

---

## Frontend — New Pages

| File | Description |
|------|-------------|
| `SavedFarms.jsx` | New page — displays buyer's saved/bookmarked farms, allows removing farms, links to individual farm pages |

---

## Frontend — Major Page Overhauls

### `GroupDetailPage.jsx`
- Added live group chat using STOMP/SockJS WebSocket
- Added matching farms panel with perfect match / partial match tabs and distance display
- Added invite code display with regenerate button (creator only)
- Added join-by-invite-code flow
- Cut selection now uses `GroupCowDiagram` with real-time conflict detection

### `SellerDashboard.jsx`
- Full seller profile editing (shop name, address, description, category)
- Certification management (add/remove from a predefined list)
- Cow type management (create, view)
- Add cattle (create individual cows linked to a cow type)
- Rating code generation button with display modal
- Location display (city/state resolved from ZIP)
- Edit account modal integrated

### `FarmListing.jsx`
- Displays full farm details — certifications, cow types with prices, description, category
- Shows farm ratings (average score, total ratings, individual rating list)
- Save/unsave farm button
- Remove saved farm directly from this page

### `FarmListingsPage.jsx`
- Fetches real seller data from `/api/seller/all`
- Displays certification badges per farm
- Links to individual farm listing pages

### `BuyerDashboard.jsx`
- Added join-by-invite-code input field
- Removed `quantity` field (deprecated)
- Location (city/state) displayed if ZIP is set
- Location prompt banner shown if no ZIP on file

---

## Frontend — New & Updated API Files

| File | Change |
|------|--------|
| `ratings.js` | New — `generateRatingCode`, `submitRating`, `getFarmRatings` |
| `seller.js` | New — `getSellerProfile`, `updateSellerProfile`, `getAllFarms`, `getCowTypes` |
| `groups.js` | Updated — added `getGroupByCode`, `regenerateInviteCode`, `getMatchingFarms`, `getGroupMessages` |
| `farm.js` | Updated — now calls real backend endpoints |

---

## Frontend — Other Changes

| File | Change |
|------|--------|
| `SellerProfileSetup.jsx` | Overhauled — now collects shop name, category, certifications, and ZIP code during signup |
| `BuyerSignup.jsx` | Added ZIP code field |
| `SellerSignup.jsx` | Added ZIP code field |
| `EditAccountModal.jsx` | Added ZIP code field and location display |
| `App.jsx` | Added routes for `SavedFarms` and `FarmListing` |
| `certifications.js` | New constants file — shared list of all supported certification types, used by seller dashboard and signup |
| `BuyerProfileSetup.jsx` | Removed `quantity` field |

---

## Tests Added

### New Unit Test Files

| File | Tests | What's Covered |
|------|-------|----------------|
| `SessionServiceTest.java` | 14 | UUID generation, session expiry, validation, deletion |
| `ZipCodeUtilTest.java` | 40 | Postal code validation (US/CA/UK), normalization, formatting, null guards |
| `RatingServiceTest.java` | 7 | Running average calculation, score validation, code uniqueness |
| `GroupServiceExtendedTest.java` | 22 | `getGroupByCode`, `regenerateInviteCode`, `getMatchingFarms` (perfect/partial/distance sort), `saveCuts` edge cases |
| `AuthControllerExtendedTest.java` | 15 | `registerBuyer`, `registerSeller`, `updateUserInfo` with session and cookie checks |
| `RatingControllerTest.java` | 19 | All rating endpoints with auth, forbidden, and error cases |

### New Integration Test Files

| File | Tests | What's Covered |
|------|-------|----------------|
| `CowServiceIntegrationTest.java` | 15 | Cow creation generates exactly 22 cuts, all cut names/sides present, seller scoping, field persistence |
| `RatingServiceIntegrationTest.java` | 20 | Full generate→submit flow, running averages, score boundaries, duplicate/used-code prevention |

### Updated Existing Tests
- `AuthServiceTest`, `BuyerServiceTest`, `CertificationServiceTest`, `RegisterTest`, `BuyerControllerTest`, `SellerControllerTest` — updated to reflect removed `quantity` field, new ZIP/geo fields, and new constructor signatures

---

## Removed

| What | Where | Why |
|------|-------|-----|
| `quantity` field | `Buyer` entity, `BuyerService`, `BuyerController`, `BuyerDashboard`, `BuyerProfileSetup`, all related tests | Deemed unnecessary — removed entirely |
