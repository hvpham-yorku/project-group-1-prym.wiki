# API Endpoints

Base URL: `http://localhost:8080`

## Authentication — `/api/auth`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register/buyer` | Register a new buyer | No |
| POST | `/api/auth/register/seller` | Register a new seller + create seller profile | No |
| POST | `/api/auth/login` | Login (buyer or seller) | No |
| POST | `/api/auth/logout` | Logout, clears `SESSION_ID` cookie | No (cookie optional) |
| GET | `/api/auth/me` | Get current logged-in user | Yes (cookie) |
| PATCH | `/api/auth/user` | Update user info (name, email, username, pic, zip) | Yes (cookie) |

## Seller — `/api/seller`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/seller/profile` | Create seller profile | No (called internally on register) |
| GET | `/api/seller/profile/{userId}` | Get seller profile + user info | Yes (must be own profile) |
| PATCH | `/api/seller/profile/{userId}` | Update seller profile | Yes (must be own profile) |
| GET | `/api/seller/all` | Get all farms (public listing) | No |
| GET | `/api/seller/{sellerId}/cow-types` | Get a seller's cow types (public) | No |

## Buyer — `/api/buyer`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/buyer/profile` | Create buyer profile | Yes (BUYER) |
| GET | `/api/buyer/profile/{userId}` | Get buyer profile | Yes (own profile only) |
| PATCH | `/api/buyer/profile/{userId}` | Update preferred cuts + phone | Yes (own profile only) |
| GET | `/api/buyer/all` | Get saved farms | Yes (BUYER) |
| PATCH | `/api/buyer/all` | Save a farm | Yes (BUYER) |
| DELETE | `/api/buyer/saved-farms` | Remove a saved farm | Yes (BUYER) |

## Groups (Buyer) — `/api/buyer/groups`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/buyer/groups/create` | Create a new buying group | Yes (BUYER) |
| GET | `/api/buyer/groups?userId={userId}` | Get groups you haven't joined | Yes (BUYER) |
| GET | `/api/buyer/groups/mine?userId={userId}` | Get your groups | Yes (BUYER) |
| GET | `/api/buyer/groups/{groupId}?userId={userId}` | Get group details | Yes (BUYER) |
| POST | `/api/buyer/groups/join/{groupId}` | Join a group | Yes (BUYER) |
| POST | `/api/buyer/groups/leave/{groupId}` | Leave a group | Yes (BUYER) |
| POST | `/api/buyer/groups/cuts/{groupId}` | Save/update your cut selections | Yes (BUYER) |
| GET | `/api/buyer/groups/by-code/{code}?userId={userId}` | Look up group by invite code | Yes (BUYER) |
| POST | `/api/buyer/groups/{groupId}/regenerate-code` | Regenerate invite code (creator only) | Yes (BUYER) |
| GET | `/api/buyer/groups/{groupId}/matching-farms?userId={userId}` | Get matching farms for group | Yes (BUYER) |
| GET | `/api/buyer/groups/{groupId}/messages?userId={userId}` | Get last 50 chat messages | Yes (BUYER) |

## Cow Types — `/api/seller/cow-types`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/seller/cow-types/{userId}` | Create a cow type (breed, price, etc.) | Yes (own session) |
| GET | `/api/seller/cow-types/{userId}` | Get all cow types for seller | Yes (own session) |
| PATCH | `/api/seller/cow-types/{userId}/{cowTypeId}` | Update a cow type | Yes (own session) |
| DELETE | `/api/seller/cow-types/{userId}/{cowTypeId}` | Delete a cow type | Yes (own session) |

## Cows — `/api/seller/cows`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/seller/cows/{userId}` | Create a cow (auto-generates 22 cuts) | Yes (own session) |
| GET | `/api/seller/cows/{userId}` | Get all cows for seller | Yes (own session) |
| GET | `/api/seller/cows/{cowId}/cuts` | Get all cuts (AVAILABLE + CLAIMED) | No |
| GET | `/api/seller/cows/{cowId}/cuts/available` | Get only AVAILABLE cuts | No |

## Certifications — `/api/seller/certifications`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/seller/certifications/{userId}` | Add a certification | Yes (SELLER only) |
| GET | `/api/seller/certifications/{userId}` | Get all certifications | Yes (own session) |
| PUT | `/api/seller/certifications/{userId}` | Replace all certifications (full set) | Yes (SELLER only) |
| DELETE | `/api/seller/certifications/{userId}/{certId}` | Delete a certification | Yes (SELLER only) |

## Ratings — `/api/ratings`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/ratings/generate-code` | Seller generates a one-time rating code | Yes (own userId) |
| POST | `/api/ratings/submit` | Buyer submits rating using a code (score 1–5) | Yes (own userId) |
| GET | `/api/ratings/{sellerUsername}` | Get a farm's ratings + average | No |

## WebSocket — Chat

| Protocol | Destination | Description |
|----------|-------------|-------------|
| STOMP/SockJS | `/ws` | WebSocket connection endpoint |
| Send | `/app/chat/{groupId}` | Send a message to a group |
| Subscribe | `/topic/group/{groupId}` | Receive messages for a group |

## Authentication

All protected endpoints use session cookies:
- On login/register, the server sets a `SESSION_ID` cookie
- Cookie is HTTP-only, `SameSite=Lax`, expires in **7 days**
- Frontend must send requests with `credentials: 'include'`
- Seller/Cow/Certification endpoints validate via `SESSION_ID` cookie directly
- Buyer/Group/Rating endpoints validate via Spring Security context (JWT-style filter populates it from the same cookie)

## Common Response Formats

**User object** (returned by auth endpoints):
```json
{
  "id": 1, "email": "...", "role": "BUYER|SELLER",
  "username": "...", "firstName": "...", "lastName": "...",
  "phoneNumber": "...", "profilePicture": "...",
  "zipCode": "...", "city": "...", "state": "...", "country": "..."
}
