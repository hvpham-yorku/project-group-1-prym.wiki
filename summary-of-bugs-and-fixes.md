# Bugs & Fixes Since ITR2

A complete list of every bug found and fixed since the ITR2 tag, compiled by reading every commit and merge since `git tag ITR2`. Organized by category.

---

## 1. Rating System Bugs

---

### BUG-01 — Rating Code Could Be Used More Than Once (Race Condition)
**Commit:** `d5f56fa` — *fix: make sure a rating code can only be used once and prevent double use of code*

**Bug:**
The original `submitRating` flow was:
1. `findByCode(code)` — fetch the code
2. `if (ratingCode.isUsed())` — check the flag
3. `ratingCode.setUsed(true)` — mark it used
4. `ratingCodeRepository.save(ratingCode)` — persist

Steps 1–4 are not atomic. Two concurrent requests could both pass the `isUsed()` check before either one writes `used = true`, allowing a single code to be redeemed twice.

**Fix:**
Replaced the read-check-write pattern with an atomic SQL `UPDATE` via a new `@Modifying` repository method:

```java
@Modifying
@Query("UPDATE RatingCode rc SET rc.used = true WHERE rc.code = :code AND rc.used = false")
int markAsUsed(@Param("code") String code);
```

If 0 rows are affected, the code was already used (or never existed) and a `RuntimeException("Invalid or already-used code.")` is thrown immediately — no second request can slip through.

---

### BUG-02 — Rating Average Recalculated from Full Table Instead of Stored Value
**Commits:** `1b7b196` — *Refactored rating average calculation*  and `a864563` — *minor fixes and added some tests*

**Bug (Part A — `submitRating`):**
After saving a new rating, the service re-queried all ratings from the database to compute the new average:

```java
List<Rating> allRatings = ratingRepository.findBySeller(seller);
double newAverage = allRatings.stream().mapToInt(Rating::getScore).average().orElse(0.0);
seller.setAverageRating(newAverage);
seller.setTotalRatings(allRatings.size());
```

This is O(n) per submission, bypasses pessimistic locking, and can produce stale values under concurrent load.

**Bug (Part B — `getFarmRatings`):**
`getFarmRatings` also computed the average on-the-fly:

```java
double average = ratings.stream().mapToInt(Rating::getScore).average().orElse(0.0);
```

Instead of returning the already-maintained `seller.getAverageRating()` field.

**Fix:**
Replaced both with an incremental running-average formula:

```java
int newTotal = seller.getTotalRatings() + 1;
double newAverage = ((seller.getAverageRating() * seller.getTotalRatings()) + score) / newTotal;
seller.setAverageRating(newAverage);
seller.setTotalRatings(newTotal);
```

`getFarmRatings` now returns `seller.getAverageRating()` and `seller.getTotalRatings()` directly from the cached fields on the `Seller` entity.

---

### BUG-03 — Lost-Update Race Condition on Seller Rating Fields
**Commit:** `a864563` — *minor fixes and added some tests*

**Bug:**
Even after fixing the average calculation formula, two concurrent rating submissions could both read the same `(averageRating, totalRatings)` snapshot from `Seller`, compute the same new average, and then one write would silently overwrite the other's update — effectively dropping one rating.

**Fix:**
Added a `PESSIMISTIC_WRITE` lock query to `SellerRepository`:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT s FROM Seller s WHERE s.id = :id")
Optional<Seller> findByIdForUpdate(@Param("id") Long id);
```

`submitRating` now calls `sellerRepository.findByIdForUpdate(...)` instead of the plain `ratingCode.getSeller()`, ensuring concurrent submissions serialize at the DB level.

---

### BUG-04 — `Seller.averageRating` / `totalRatings` Had No `@Column` Annotation and Duplicate Declarations
**Commits:** `76bd5bd` — *fixed issue with rating values*  and `1b7b196`

**Bug:**
The `Seller` model had `averageRating` and `totalRatings` declared without `@Column(nullable = false)` and without Java default values, meaning they defaulted to the Java primitive defaults (`0.0` / `0`), but nothing enforced this at the database level. One intermediate commit accidentally introduced duplicate field declarations, causing a compilation error:

```java
private double averageRating = 0.0;   // duplicate 1
private int totalRatings = 0;         // duplicate 2
...
@Column(nullable = false)
private double averageRating = 0.0;   // duplicate — compile error
```

**Fix:**
Deduplicated and applied proper annotations:

```java
@Column(nullable = false)
private double averageRating = 0.0;

@Column(nullable = false)
private int totalRatings = 0;
```

---

### BUG-05 — Missing Security Config Rules for Rating Endpoints
**Commit:** `f191cf8` — *Added generate rating code UI and fixed security config*

**Bug:**
Spring Security had no rules for `/api/ratings/**`. The `/api/seller/**` catch-all was blocking buyers from accessing `/api/ratings/submit`, and `/api/ratings/generate-code` was potentially accessible to non-sellers.

**Fix:**
Added explicit rules before the catch-alls:

```java
.requestMatchers("/api/ratings/generate-code").hasRole("SELLER")
.requestMatchers("/api/ratings/submit").hasRole("BUYER")
.requestMatchers(HttpMethod.GET, "/api/ratings/**").permitAll()
```

---

## 2. Certification Bugs

---

### BUG-06 — `deleteCertification` Had No Ownership Check
**Commit:** `a864563` — *minor fixes and added some tests*

**Bug:**
`certificationService.deleteCertification(certId)` deleted any certification by ID with no verification that the certification belonged to the requesting seller. A seller could delete another seller's certifications simply by guessing the cert ID.

**Fix:**
Method signature changed to `deleteCertification(Long userId, Long certId)`. The service now:
1. Fetches the seller by `userId`
2. Fetches the cert by `certId`
3. Verifies `cert.getSeller().getId().equals(seller.getId())`
4. Throws `"Certification does not belong to this seller"` if ownership fails

---

### BUG-07 — `CertificationController` Missing `SELLER` Role Check on Add/Update/Delete Endpoints
**Commits:** `0339e14` — *Added annotations to deleteBySellerId and SELLER role check on certifications endpoints*  and `a864563`

**Bug:**
The `PUT /certifications` (bulk replace) and `DELETE /certifications` endpoints validated the session (so the user had to be logged in) but never checked `user.getRole() == SELLER`. Any authenticated `BUYER` could call these endpoints.

**Fix:**
Added role guard to all three mutating endpoints:

```java
if (sessionUser.get().getRole() != User.Role.SELLER) {
    return ResponseEntity.status(403).body(Map.of("error", "Only sellers can update certifications"));
}
```

---

### BUG-08 — `CertificationRepository.deleteBySellerId` Missing `@Modifying` Annotation
**Commits:** `0339e14` and `777e7cc` — *minor fixes dealing with promise states and refetching server state*

**Bug:**
`void deleteBySellerId(Long sellerId)` is a bulk-delete derived query. Spring Data JPA requires `@Modifying` on any `@Query` or derived mutation that isn't a simple `save`/`delete(entity)`. Without it, the method executes as a `SELECT` (or throws at runtime), meaning calling `setCertifications` would insert new certs without deleting the old ones first, creating duplicates.

**Fix:**
Added `@Modifying` and `@Transactional` to the method:

```java
@Modifying
@Transactional
void deleteBySellerId(Long sellerId);
```

---

### BUG-09 — `setCertifications` Silent Failure on Invalid Enum Name
**Commit:** `38d3b27` — *Added better error message handling to certification service method*

**Bug:**
`Certification.CertificationType.valueOf(name)` threw a bare `IllegalArgumentException` with the message `"No enum constant com.prym.backend.model.Certification.CertificationType.FOO"` — an opaque error that leaked internal class names to the frontend.

**Fix:**
Wrapped in try/catch and rethrows with a human-readable message listing all valid options:

```java
try {
    cert.setName(Certification.CertificationType.valueOf(name));
} catch (IllegalArgumentException e) {
    String valid = Arrays.stream(Certification.CertificationType.values())
            .map(Enum::name).collect(Collectors.joining(", "));
    throw new RuntimeException("Invalid certification: " + name + ". Valid options: " + valid);
}
```

---

## 3. Saved Farms Bugs

---

### BUG-10 — `getSavedFarms` and `saveFarm` Used Non-Existent `@PathVariable`
**Commit:** `db2f814` — *fixed saved farms not showing*

**Bug:**
`GET /api/buyer/all` and `PATCH /api/buyer/all` had `@PathVariable Long userId` in their method signatures, but the URL had no `{userId}` segment — causing Spring to throw a `MissingPathVariableException` on every request, so saved farms never loaded.

**Fix:**
Removed the path variable from both methods and replaced with:

```java
Long userId = getLoggedInUserId();
```

---

### BUG-11 — `removeSavedFarm` Endpoint Had Wrong Path Variable Format
**Commit:** `fdeb030` — *fixed issue with remove api endpoint not working*

**Bug:**
`DELETE /api/buyer/all/{farm}` — the path included `{farm}` as a path variable, but the frontend was sending the farm object as a JSON request body (not in the URL). The mapping never matched.

**Fix:**
Changed to `@DeleteMapping("/all")` with `@RequestBody Seller farm`.

---

### BUG-12 — `removeSavedFarm` Frontend Request Missing Content-Type and Body
**Commit:** `fdeb030`

**Bug:**
`farm.js` called `DELETE /api/buyer/all` with only `credentials: 'include'` — no `Content-Type: application/json` header and no body. The backend expected a JSON body to deserialize into a `Seller` object.

**Fix:**

```js
const response = await fetch("/api/buyer/all", {
    method: 'DELETE',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',
    body: JSON.stringify(farm)
});
if (!response.ok) throw new Error(`Failed to remove farm: ${response.status}`);
```

---

### BUG-13 — `removeSavedFarm` Endpoint Renamed but Frontend Still Calling Old URL
**Commit:** `f6a3112` — *fixes applied*

**Bug:**
The backend endpoint was renamed from `/api/buyer/all` to `/api/buyer/saved-farms`, but `farm.js` was still calling `/api/buyer/all`. Every unsave attempt returned 404.

**Fix:**
Updated `farm.js`:

```js
const response = await fetch("/api/buyer/saved-farms", { ... });
```

---

### BUG-14 — `removeSavedFarm` Missing Null Check for `sellerId`
**Commit:** `f6a3112`

**Bug:**
`BuyerController.removeSavedFarm` extracted `body.get("sellerId")` with no null check. If the request body was malformed, the service call would receive `null` and throw an opaque NullPointerException instead of a proper error response.

**Fix:**

```java
if (sellerId == null) {
    return ResponseEntity.badRequest().body(Map.of("error", "sellerId is required"));
}
```

---

### BUG-15 — Saved Farms Filter Used Reference Equality Instead of ID Comparison
**Commit:** `f6a3112`

**Bug:**
In `SavedFarms.jsx`, after an unsave the local state was updated with:

```js
setFarms((prev) => prev.filter((f) => f != farm));
```

JavaScript objects are compared by reference — `f != farm` is always `true` for different object instances (even with the same data), so the filter never removed anything.

**Fix:**

```js
setFarms((prev) => prev.filter((f) => f.id !== farm.id));
```

---

### BUG-16 — `saveFarm` Allowed Duplicate Saves
**Commit:** `8f971b6` — *minor fixes*

**Bug:**
Every click of "Save Farm" called `buyerService.saveFarm(userId, farm)` unconditionally — if a buyer clicked the button twice or navigated back and clicked again, the farm could be added to the join table multiple times.

**Fix:**

```java
Buyer buyer = buyerService.getBuyerProfile(userId);
if (!buyer.getSavedFarms().contains(farm)) {
    buyer = buyerService.saveFarm(userId, farm);
}
```

---

## 4. SellerService / Seller Dashboard Bugs

---

### BUG-17 — `updateSellerProfile` Overwrote Fields with `null`
**Commit:** `792cbd4` — *fixed the shopname not showing in seller dashboard*

**Bug:**
`SellerService.updateSellerProfile` unconditionally set all four fields:

```java
seller.setShopName(shopName);
seller.setShopAddress(shopAddress);
seller.setDescription(description);
seller.setCategory(category);
```

If the frontend only sent `shopName` and left the others as `null`, the service erased the existing `shopAddress`, `description`, and `category` — causing the shop name and other fields to disappear from the dashboard after any partial update.

**Fix:**

```java
if (shopName != null)    seller.setShopName(shopName);
if (shopAddress != null) seller.setShopAddress(shopAddress);
if (description != null) seller.setDescription(description);
if (category != null)    seller.setCategory(category);
```

---

### BUG-18 — Seller Profile Setup Page Broken (Certification API Not Called)
**Commit:** `ec38edd` — *fixed the seller complete signup page*

**Bug:**
The `SellerProfileSetup.jsx` page was missing the `setCertifications` API call entirely. Sellers completing their sign-up would see the certs UI, select options, and submit — but the certifications were never sent to the backend.

**Fix:**
Added the full cert flow: `updateSellerProfile` to save description, then `setCertifications` to save selected certifications, with proper async sequencing.

---

## 5. Frontend / UI Bugs

---

### BUG-19 — Save Farm Button Had `OnClick` Instead of `onClick` and Called Function Immediately
**Commit:** `8f971b6`

**Bug:**
In `FarmListing.jsx`:

```jsx
<button style={styles.button} OnClick={saveFarm(farm)}>Save Farm</button>
```

Two problems:
1. `OnClick` (capital O) is not a valid React event — the button had no click handler.
2. `saveFarm(farm)` (no arrow function wrapper) called the function immediately on every render instead of on click.

**Fix:**

```jsx
<button style={styles.button} onClick={() => saveFarm(farm)}>Save Farm</button>
```

---

### BUG-20 — JSX Style Object Used Assignment Syntax (`=`) Instead of Colon (`:`)
**Commit:** `76bd5bd` — *fixed issue with rating values*

**Bug:**
`FarmListing.jsx` had:

```jsx
<div style={{width='100%', height='300'}} alt="farm image"/>
```

Using `=` inside an object literal is a JavaScript syntax error — this would cause the entire component to crash.

**Fix:**

```jsx
<div style={{width: '100%', height: '300'}} />
```

---

### BUG-21 — `ProtectedRoute` Redirected Buyers to Wrong URL
**Commit:** `0501e29` — *fixed main page*

**Bug:**
In `App.jsx`, when a buyer tried to access a seller-only route they were redirected to `/buyer/farmlistings`. This route does not exist as a standalone path in the router (farm listings live under `/buyer/farmlistings` but as a nested layout). Additionally, the post-login redirect for buyers sent them to `/buyer/farmlistings` instead of their profile page.

**Fix:**
Changed both redirect targets to `/buyer/profile` — the correct buyer landing page:

```jsx
<Navigate to={user.role === 'BUYER' ? '/buyer/profile' : '/seller/dashboard'} />
```

---

### BUG-22 — `BuyerDashboard` Had a Confusing "← Back" Button with No Context
**Commit:** `0501e29`

**Bug:**
`BuyerDashboard.jsx` had a "← Back" button in the banner that linked to `/buyer/farmlistings`. On a dashboard page there is no prior context to "go back" to — it was misleading and caused navigation confusion.

**Fix:**
Removed the button and its associated style (`backBtn`) entirely.

---

### BUG-23 — `getCowTypes` Missing `credentials: 'include'`
**Commit:** `f6a3112`

**Bug:**
`farm.js`:

```js
const response = await fetch(`/api/seller/${farmId}/cow-types`);
```

The session cookie (`SESSION_ID`) was not sent because `credentials: 'include'` was missing. The backend authenticated this endpoint for logged-in users, so the request returned 401/403.

**Fix:**

```js
const response = await fetch(`/api/seller/${farmId}/cow-types`, { credentials: 'include' });
```

---

### BUG-24 — `deleteCowType` Crashed on HTTP 204 No Content Response
**Commit:** `f6a3112`

**Bug:**
After a successful delete, the backend returned HTTP `204 No Content` with an empty body. `seller.js` then called `response.json()` unconditionally — which throws a JSON parse error on an empty body.

**Fix:**

```js
if (response.status === 204) return {};
const data = await response.json();
```

---

### BUG-25 — `SellerProfileSetup` Ran `updateSellerProfile` and `setCertifications` in Parallel
**Commit:** `777e7cc` — *minor fixes dealing with promise states and refetching server state*

**Bug:**
`Promise.all([updateSellerProfile(...), setCertifications(...)])` runs both concurrently. `setCertifications` deletes all existing certs and re-inserts the selected ones. If both run at the same time, a read of the seller's certifications mid-flight can return a partial or empty list.

**Fix:**
Changed to sequential `await`:

```js
await updateSellerProfile(user.id, { description });
await setCertifications(user.id, selectedCerts);
```

---

## 6. Model / Data Bugs

---

### BUG-26 — `Buyer` Model Had a Dead `quantity` Field Everywhere
**Commit:** `4f27ce1` — *removed all instances of the quantity field since it is useless*

**Bug:**
The `Buyer` model had a `quantity` field (`"Quarter cow"`, `"Half cow"`, `"Whole cow"`) that was propagated through `BuyerService`, `BuyerController`, `BuyerProfileSetup.jsx`, `BuyerDashboard.jsx`, `buyer.js`, and every related test. This field was never used in any business logic — the group cut-selection system (`claimedCuts`) made it redundant, and having it in the API confused implementers about what data belonged where.

**Fix:**
Removed the `quantity` column from `Buyer` entity, removed the parameter from `createBuyerProfile` and `updateBuyerProfile` service methods, removed the field from the controller request parsing, removed the UI input from `BuyerProfileSetup.jsx` and `BuyerDashboard.jsx`, and updated all unit/integration tests.

---

### BUG-27 — Data Initializers Had Too Few CowTypes per Seller
**Commits:** `128c4a3` — *fixed the data initializers*  and `602de1d` — *fixed the data initializers*

**Bug:**
Most seed sellers only had 2 cow types. The farm listing pages showed very sparse results, and the group matching system (which filters by breed) would find no matches for most breed searches.

**Fix:**
Each of the 10 seed sellers now has 5 cow types — one of each breed (`GRASS_FED`, `ANGUS`, `HERITAGE`, `WAGYU`, `CONVENTIONAL`) — filling the listings with realistic variety.

---

## 7. Test Bugs

---

### BUG-28 — `GroupServiceTest` Missing Mock for `groupRepository.findById`
**Commit:** `25346b7` — *Fixed test cases in GroupServiceTest.java*

**Bug:**
Three tests for `leaveGroup` were missing:

```java
when(groupRepository.findById(100L)).thenReturn(Optional.of(testGroup));
```

The `leaveGroup` service method was updated to call `groupRepository.findById` but the tests were not updated, causing them to return `Optional.empty()` and throw an unexpected `RuntimeException`.

**Fix:**
Added the missing mock to all three affected tests (`leaveGroup_DeletesGroupWhenEmpty`, `leaveGroup_GroupStillHasOtherMembers`, `leaveGroup_NotMember`).

---

### BUG-29 — Unit Test H2 Datasource Username Was Wrong
**Commit:** `3cc9de6` — *fixed db connection issue*

**Bug:**
`backend/src/test/resources/application.properties` had:

```properties
spring.datasource.username=sa
spring.datasource.password=PRYM2026#1
```

`sa` is the H2 default username, but the password `PRYM2026#1` is the PostgreSQL password. H2 with username `sa` ignores the password by default but this mismatch was inconsistent and caused test startup failures in some configurations.

**Fix:**

```properties
spring.datasource.username=postgres
```

---

### BUG-30 — `SellerControllerTest` Mock Signature Mismatch After `deleteCertification` Refactor
**Commit:** `a864563`

**Bug:**
After `deleteCertification` was changed from `deleteCertification(Long certId)` to `deleteCertification(Long userId, Long certId)`, the `CertificationControllerTest` still had:

```java
verify(certificationService).deleteCertification(5L);
```

This no longer matched the new method signature and caused the test to fail.

**Fix:**

```java
verify(certificationService).deleteCertification(1L, 5L);
```

---

## Summary Table

| # | Category | Bug Description | Commit(s) |
|---|----------|----------------|-----------|
| 01 | Rating | Rating code double-use race condition | `d5f56fa` |
| 02 | Rating | Average recalculated from full table instead of stored value | `1b7b196`, `a864563` |
| 03 | Rating | Lost-update race on seller rating fields | `a864563` |
| 04 | Rating | Missing `@Column` + duplicate field declarations on Seller | `76bd5bd`, `1b7b196` |
| 05 | Rating | Missing security config rules for rating endpoints | `f191cf8` |
| 06 | Certification | `deleteCertification` had no ownership check | `a864563` |
| 07 | Certification | Missing SELLER role check on mutating cert endpoints | `0339e14`, `a864563` |
| 08 | Certification | `deleteBySellerId` missing `@Modifying` annotation | `0339e14`, `777e7cc` |
| 09 | Certification | Silent failure on invalid certification enum name | `38d3b27` |
| 10 | Saved Farms | `getSavedFarms`/`saveFarm` used non-existent `@PathVariable` | `db2f814` |
| 11 | Saved Farms | `removeSavedFarm` endpoint had path variable instead of body | `fdeb030` |
| 12 | Saved Farms | `removeSavedFarm` frontend request missing Content-Type and body | `fdeb030` |
| 13 | Saved Farms | `removeSavedFarm` frontend still calling old endpoint URL | `f6a3112` |
| 14 | Saved Farms | `removeSavedFarm` missing null check for `sellerId` | `f6a3112` |
| 15 | Saved Farms | Filter used reference equality (`!=`) instead of ID comparison | `f6a3112` |
| 16 | Saved Farms | `saveFarm` allowed duplicate saves with no guard | `8f971b6` |
| 17 | Seller | `updateSellerProfile` overwrote fields with `null` on partial updates | `792cbd4` |
| 18 | Seller | Seller profile setup page never sent certifications to backend | `ec38edd` |
| 19 | Frontend | Save Farm button had `OnClick` (wrong case) and called function on render | `8f971b6` |
| 20 | Frontend | JSX style used `=` assignment syntax instead of `:` colon | `76bd5bd` |
| 21 | Frontend | `ProtectedRoute` redirected buyers to wrong URL | `0501e29` |
| 22 | Frontend | `BuyerDashboard` had confusing "← Back" button with no context | `0501e29` |
| 23 | Frontend | `getCowTypes` missing `credentials: 'include'` | `f6a3112` |
| 24 | Frontend | `deleteCowType` crashed on HTTP 204 No Content response | `f6a3112` |
| 25 | Frontend | `SellerProfileSetup` ran parallel promises that caused a race condition | `777e7cc` |
| 26 | Model | Dead `quantity` field on `Buyer` propagated through entire stack | `4f27ce1` |
| 27 | Data | Seed sellers had too few cow types (2 instead of 5) | `128c4a3`, `602de1d` |
| 28 | Tests | `GroupServiceTest` missing `groupRepository.findById` mock | `25346b7` |
| 29 | Tests | Unit test H2 datasource username was `sa` instead of `postgres` | `3cc9de6` |
| 30 | Tests | `CertificationControllerTest` mock didn't match refactored method | `a864563` |
