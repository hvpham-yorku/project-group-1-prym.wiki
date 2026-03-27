# bugs & fixes since ITR2

Every bug found and fixed since the ITR2 tag, pulled from reading each commit and merge in `git log ITR2..HEAD`. Organized by area.

---

## 1. rating system

---

### BUG-01 — rating code could be used more than once
**commit:** `d5f56fa`

The original `submitRating` flow was:
1. `findByCode(code)` — fetch the code
2. `if (ratingCode.isUsed())` — check the flag
3. `ratingCode.setUsed(true)` — mark it used
4. `ratingCodeRepository.save(ratingCode)` — persist

steps 1–4 are not atomic. two concurrent requests could both pass the `isUsed()` check before either one writes `used = true`, letting the same code be redeemed twice.

**fix:** replaced the read-check-write pattern with an atomic SQL `UPDATE` via a new `@Modifying` repository method:

```java
@Modifying
@Query("UPDATE RatingCode rc SET rc.used = true WHERE rc.code = :code AND rc.used = false")
int markAsUsed(@Param("code") String code);
```

if 0 rows are affected, the code was already used (or never existed) and throws `"Invalid or already-used code."` immediately.

---

### BUG-02 — rating average was being recalculated from the full table on every submission
**commits:** `1b7b196`, `a864563`

after saving a new rating, the service re-queried all ratings from the database to recompute the average:

```java
List<Rating> allRatings = ratingRepository.findBySeller(seller);
double newAverage = allRatings.stream().mapToInt(Rating::getScore).average().orElse(0.0);
seller.setAverageRating(newAverage);
seller.setTotalRatings(allRatings.size());
```

this is O(n) per submission and can produce stale values under concurrent load. `getFarmRatings` had the same problem — it was also recalculating instead of reading the stored `averageRating` field.

**fix:** replaced both with an incremental running average:

```java
int newTotal = seller.getTotalRatings() + 1;
double newAverage = ((seller.getAverageRating() * seller.getTotalRatings()) + score) / newTotal;
seller.setAverageRating(newAverage);
seller.setTotalRatings(newTotal);
```

`getFarmRatings` now reads `seller.getAverageRating()` and `seller.getTotalRatings()` directly from the cached fields.

---

### BUG-03 — lost-update race condition on seller rating fields
**commit:** `a864563`

even after fixing the average formula, two concurrent rating submissions could both read the same `(averageRating, totalRatings)` snapshot, compute the same new average independently, and one write would silently overwrite the other — effectively dropping a rating.

**fix:** added a pessimistic write lock to `SellerRepository`:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT s FROM Seller s WHERE s.id = :id")
Optional<Seller> findByIdForUpdate(@Param("id") Long id);
```

`submitRating` now calls `sellerRepository.findByIdForUpdate(...)` so concurrent submissions serialize at the DB level.

---

### BUG-04 — `averageRating` and `totalRatings` had no `@Column` annotation and were declared twice
**commits:** `76bd5bd`, `1b7b196`

the `Seller` model originally had these fields with no `@Column(nullable = false)` and no java defaults. an intermediate commit accidentally introduced duplicate declarations that caused a compile error:

```java
private double averageRating = 0.0;   // first declaration
private int totalRatings = 0;
...
@Column(nullable = false)
private double averageRating = 0.0;   // duplicate — doesn't compile
```

**fix:** deduplicated with proper annotations:

```java
@Column(nullable = false)
private double averageRating = 0.0;

@Column(nullable = false)
private int totalRatings = 0;
```

---

### BUG-05 — no security config rules for rating endpoints
**commit:** `f191cf8`

spring security had no rules for `/api/ratings/**`. the `/api/seller/**` catch-all was blocking buyers from hitting `/api/ratings/submit`, and `/api/ratings/generate-code` wasn't locked to sellers.

**fix:**

```java
.requestMatchers("/api/ratings/generate-code").hasRole("SELLER")
.requestMatchers("/api/ratings/submit").hasRole("BUYER")
.requestMatchers(HttpMethod.GET, "/api/ratings/**").permitAll()
```

---

## 2. certifications

---

### BUG-06 — `deleteCertification` had no ownership check
**commit:** `a864563`

`certificationService.deleteCertification(certId)` deleted any cert by ID with no check that it actually belonged to the requesting seller. any seller could delete another seller's certifications by guessing the cert ID.

**fix:** method signature changed to `deleteCertification(Long userId, Long certId)`. it now fetches the seller by `userId`, fetches the cert by `certId`, and verifies `cert.getSeller().getId().equals(seller.getId())` before deleting.

---

### BUG-07 — bulk update and delete cert endpoints were missing a seller role check
**commits:** `0339e14`, `a864563`

`PUT /certifications` (bulk replace) and `DELETE /certifications` checked that the session was valid but never checked if the user was a `SELLER`. any logged-in buyer could have called these.

**fix:**

```java
if (sessionUser.get().getRole() != User.Role.SELLER) {
    return ResponseEntity.status(403).body(Map.of("error", "Only sellers can update certifications"));
}
```

---

### BUG-08 — `deleteBySellerId` was missing `@Modifying`
**commits:** `0339e14`, `777e7cc`

`void deleteBySellerId(Long sellerId)` is a bulk delete. spring data JPA requires `@Modifying` on any derived mutation that isn't a plain `save`/`delete(entity)`. without it the method runs as a select (or throws at runtime), so `setCertifications` was inserting new certs without deleting the old ones first — creating duplicates.

**fix:**

```java
@Modifying
@Transactional
void deleteBySellerId(Long sellerId);
```

---

### BUG-09 — invalid certification name threw a cryptic internal error
**commit:** `38d3b27`

`Certification.CertificationType.valueOf(name)` threw `IllegalArgumentException: No enum constant com.prym.backend.model.Certification.CertificationType.FOO` — the full internal class path was leaking to the frontend and gave no hint of what valid values looked like.

**fix:** wrapped in try/catch, now throws a readable message:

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

## 3. saved farms

---

### BUG-10 — `getSavedFarms` and `saveFarm` declared a `@PathVariable` that wasn't in the URL
**commit:** `db2f814`

`GET /api/buyer/all` and `PATCH /api/buyer/all` both had `@PathVariable Long userId` in their signatures, but the URL had no `{userId}` segment. spring threw `MissingPathVariableException` on every call, so saved farms never loaded.

**fix:** removed the path variable and switched to `getLoggedInUserId()`.

---

### BUG-11 — `removeSavedFarm` endpoint was mapping farm ID as a path variable
**commit:** `fdeb030`

`DELETE /api/buyer/all/{farm}` expected the farm ID in the URL, but the frontend was sending the whole farm object as a JSON body. the mapping never matched.

**fix:** changed to `@DeleteMapping("/all")` with `@RequestBody Seller farm`.

---

### BUG-12 — `removeSavedFarm` request was missing the content-type header and body
**commit:** `fdeb030`

`farm.js` was calling `DELETE /api/buyer/all` with only `credentials: 'include'` — no `Content-Type` and no body. the backend was expecting a JSON body to deserialize into a `Seller`.

**fix:**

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

### BUG-13 — endpoint was renamed on the backend but the frontend was still calling the old URL
**commit:** `f6a3112`

the remove endpoint was renamed from `/api/buyer/all` to `/api/buyer/saved-farms`, but `farm.js` wasn't updated. every unsave attempt returned 404.

**fix:** updated `farm.js` to call `/api/buyer/saved-farms`.

---

### BUG-14 — `removeSavedFarm` had no null check on `sellerId`
**commit:** `f6a3112`

`BuyerController.removeSavedFarm` extracted `body.get("sellerId")` with no null guard. a malformed request would pass `null` into the service and throw a NullPointerException with no useful error message.

**fix:**

```java
if (sellerId == null) {
    return ResponseEntity.badRequest().body(Map.of("error", "sellerId is required"));
}
```

---

### BUG-15 — saved farms filter used reference equality instead of comparing IDs
**commit:** `f6a3112`

in `SavedFarms.jsx`:

```js
setFarms((prev) => prev.filter((f) => f != farm));
```

javascript objects are compared by reference, so `f != farm` is always `true` for different object instances even if the data is identical — the filter never removed anything.

**fix:**

```js
setFarms((prev) => prev.filter((f) => f.id !== farm.id));
```

---

### BUG-16 — clicking "save farm" multiple times added duplicates
**commit:** `8f971b6`

every click unconditionally called `buyerService.saveFarm(userId, farm)` — no guard against saving the same farm twice. double-clicking or navigating away and back would add duplicates to the join table.

**fix:**

```java
Buyer buyer = buyerService.getBuyerProfile(userId);
if (!buyer.getSavedFarms().contains(farm)) {
    buyer = buyerService.saveFarm(userId, farm);
}
```

---

## 4. seller service / dashboard

---

### BUG-17 — `updateSellerProfile` was overwriting fields with null on partial updates
**commit:** `792cbd4`

`SellerService.updateSellerProfile` was unconditionally setting all four fields:

```java
seller.setShopName(shopName);
seller.setShopAddress(shopAddress);
seller.setDescription(description);
seller.setCategory(category);
```

if the frontend only sent `shopName` and left the others as `null`, the service erased the existing `shopAddress`, `description`, and `category`. that's why fields were disappearing from the dashboard after any edit.

**fix:**

```java
if (shopName != null)    seller.setShopName(shopName);
if (shopAddress != null) seller.setShopAddress(shopAddress);
if (description != null) seller.setDescription(description);
if (category != null)    seller.setCategory(category);
```

---

### BUG-18 — seller profile setup page never actually saved certifications
**commit:** `ec38edd`

`SellerProfileSetup.jsx` was missing the `setCertifications` API call entirely. sellers would go through the sign-up flow, pick their certifications, submit — and nothing was sent to the backend.

**fix:** added the full cert flow after `updateSellerProfile` completes.

---

## 5. frontend / UI

---

### BUG-19 — save farm button used `OnClick` (wrong case) and called the function on render
**commit:** `8f971b6`

```jsx
<button style={styles.button} OnClick={saveFarm(farm)}>Save Farm</button>
```

two problems: `OnClick` with a capital O is not a valid react prop — so the button had no click handler. and `saveFarm(farm)` without an arrow wrapper runs immediately on every render.

**fix:**

```jsx
<button style={styles.button} onClick={() => saveFarm(farm)}>Save Farm</button>
```

---

### BUG-20 — JSX style object used `=` instead of `:`
**commit:** `76bd5bd`

```jsx
<div style={{width='100%', height='300'}} alt="farm image"/>
```

`=` inside an object literal is a syntax error — the whole component would crash on load.

**fix:**

```jsx
<div style={{width: '100%', height: '300'}} />
```

---

### BUG-21 — `ProtectedRoute` was sending buyers to the wrong URL
**commit:** `0501e29`

when a buyer tried to access a seller-only route they were redirected to `/buyer/farmlistings`, which isn't a valid standalone route. the post-login redirect for buyers had the same wrong path.

**fix:** both redirects changed to `/buyer/profile`.

---

### BUG-22 — buyer dashboard had a "← back" button that pointed nowhere useful
**commit:** `0501e29`

`BuyerDashboard.jsx` had a back button linking to `/buyer/farmlistings` in the banner. on a dashboard page there's no prior context to go back to — it was just confusing.

**fix:** removed the button and its style entirely.

---

### BUG-23 — `getCowTypes` was missing `credentials: 'include'`
**commit:** `f6a3112`

```js
const response = await fetch(`/api/seller/${farmId}/cow-types`);
```

the session cookie wasn't being sent, so the backend rejected the request with 401/403.

**fix:**

```js
const response = await fetch(`/api/seller/${farmId}/cow-types`, { credentials: 'include' });
```

---

### BUG-24 — `deleteCowType` crashed when the backend returned 204 no content
**commit:** `f6a3112`

after a successful delete the backend returned HTTP 204 with no body. `seller.js` called `response.json()` unconditionally, which throws a parse error on an empty body.

**fix:**

```js
if (response.status === 204) return {};
const data = await response.json();
```

---

### BUG-25 — `SellerProfileSetup` ran `updateSellerProfile` and `setCertifications` in parallel
**commit:** `777e7cc`

`Promise.all([updateSellerProfile(...), setCertifications(...)])` ran both at the same time. `setCertifications` deletes all existing certs and re-inserts — if a read happened mid-flight the certs list could come back empty or partial.

**fix:** changed to sequential awaits:

```js
await updateSellerProfile(user.id, { description });
await setCertifications(user.id, selectedCerts);
```

---

## 6. model / data

---

### BUG-26 — `Buyer` model had a dead `quantity` field across the whole stack
**commit:** `4f27ce1`

the `Buyer` model had a `quantity` field (`"Quarter cow"`, `"Half cow"`, etc.) that was wired through the service, controller, frontend pages, and every test — but never used in any actual business logic. the group cut-selection system already handled this concern. it was just dead weight everywhere.

**fix:** removed `quantity` from the entity, service methods, controller, all frontend pages, and all tests.

---

### BUG-27 — seed sellers had too few cow types
**commits:** `128c4a3`, `602de1d`

most seed sellers only had 2 cow types. the farm listing pages looked sparse and the group matching feature (which filters by breed) found no results for most searches.

**fix:** each of the 10 seed sellers now has 5 cow types, one per breed (`GRASS_FED`, `ANGUS`, `HERITAGE`, `WAGYU`, `CONVENTIONAL`).

---

## 7. tests

---

### BUG-28 — `GroupServiceTest` was missing a mock for `groupRepository.findById`
**commit:** `25346b7`

three `leaveGroup` tests were failing because the service method was updated to call `groupRepository.findById(100L)` but the tests never added a mock for it — so it returned `Optional.empty()` and threw an unexpected exception.

**fix:** added `when(groupRepository.findById(100L)).thenReturn(Optional.of(testGroup))` to all three affected tests.

---

### BUG-29 — unit test H2 datasource username was wrong
**commit:** `3cc9de6`

`backend/src/test/resources/application.properties` had:

```properties
spring.datasource.username=sa
spring.datasource.password=PRYM2026#1
```

`sa` is the H2 default but the password was the postgres one. this mismatch caused startup failures in some test configurations.

**fix:** changed username to `postgres`.

---

### BUG-30 — `CertificationControllerTest` mock didn't match the refactored method signature
**commit:** `a864563`

after `deleteCertification(Long certId)` was changed to `deleteCertification(Long userId, Long certId)`, the test still had:

```java
verify(certificationService).deleteCertification(5L);
```

this no longer matched and the test failed.

**fix:**

```java
verify(certificationService).deleteCertification(1L, 5L);
```

---

## summary

| # | area | bug | commit(s) |
|---|------|-----|-----------|
| 01 | rating | rating code double-use race condition | `d5f56fa` |
| 02 | rating | average recalculated from full table on every submission | `1b7b196`, `a864563` |
| 03 | rating | lost-update race on seller rating fields | `a864563` |
| 04 | rating | missing `@Column` and duplicate field declarations on seller | `76bd5bd`, `1b7b196` |
| 05 | rating | no security config rules for rating endpoints | `f191cf8` |
| 06 | certifications | `deleteCertification` had no ownership check | `a864563` |
| 07 | certifications | bulk cert endpoints missing seller role check | `0339e14`, `a864563` |
| 08 | certifications | `deleteBySellerId` missing `@Modifying` | `0339e14`, `777e7cc` |
| 09 | certifications | invalid cert name threw cryptic internal error | `38d3b27` |
| 10 | saved farms | `getSavedFarms`/`saveFarm` declared non-existent `@PathVariable` | `db2f814` |
| 11 | saved farms | `removeSavedFarm` endpoint used path variable instead of body | `fdeb030` |
| 12 | saved farms | remove request missing content-type and body | `fdeb030` |
| 13 | saved farms | frontend still calling old endpoint URL after rename | `f6a3112` |
| 14 | saved farms | missing null check for `sellerId` | `f6a3112` |
| 15 | saved farms | filter used `!=` reference equality instead of ID comparison | `f6a3112` |
| 16 | saved farms | no guard against saving the same farm twice | `8f971b6` |
| 17 | seller | `updateSellerProfile` overwrote fields with null on partial updates | `792cbd4` |
| 18 | seller | seller profile setup never sent certifications to backend | `ec38edd` |
| 19 | frontend | save farm button used `OnClick` (wrong case) and ran on render | `8f971b6` |
| 20 | frontend | JSX style object used `=` assignment syntax instead of `:` | `76bd5bd` |
| 21 | frontend | `ProtectedRoute` sent buyers to wrong URL | `0501e29` |
| 22 | frontend | buyer dashboard had a pointless "← back" button | `0501e29` |
| 23 | frontend | `getCowTypes` missing `credentials: 'include'` | `f6a3112` |
| 24 | frontend | `deleteCowType` crashed on 204 no content response | `f6a3112` |
| 25 | frontend | seller setup ran profile update and cert save in parallel | `777e7cc` |
| 26 | model | dead `quantity` field on `Buyer` wired through entire stack | `4f27ce1` |
| 27 | data | seed sellers only had 2 cow types instead of 5 | `128c4a3`, `602de1d` |
| 28 | tests | `GroupServiceTest` missing `groupRepository.findById` mock | `25346b7` |
| 29 | tests | unit test H2 datasource username was `sa` instead of `postgres` | `3cc9de6` |
| 30 | tests | cert controller test mock didn't match refactored method signature | `a864563` |
