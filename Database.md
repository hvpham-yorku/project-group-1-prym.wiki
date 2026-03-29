# Database Schema

## Overview

PRYM uses PostgreSQL as its persistent database, running locally on port `5432`.
Database name: `prymdb`. See `database/README.md` for full setup instructions.

---

## Tables

### users
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| role | VARCHAR(50) | NOT NULL — `BUYER` or `SELLER` |
| username | VARCHAR(255) | UNIQUE, NOT NULL |
| first_name | VARCHAR(255) | NOT NULL |
| last_name | VARCHAR(255) | NOT NULL |
| phone_number | VARCHAR(255) | NOT NULL |
| zip_code | VARCHAR(255) | nullable |
| latitude | DOUBLE | nullable — resolved from zip via geocoding |
| longitude | DOUBLE | nullable — resolved from zip via geocoding |
| city | VARCHAR(255) | nullable — resolved from zip via Nominatim |
| state | VARCHAR(255) | nullable — resolved from zip via Nominatim |
| country | VARCHAR(255) | nullable — resolved from zip via Nominatim |
| profile_picture | TEXT | Base64 encoded image, nullable |
| created_at | TIMESTAMP | set on insert |

### sessions
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| session_id | VARCHAR(255) | UNIQUE, NOT NULL |
| user_id | BIGINT | FOREIGN KEY → users.id |
| created_at | TIMESTAMP | NOT NULL |
| expires_at | TIMESTAMP | NOT NULL — 7 days after creation |

### buyers
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| user_id | BIGINT | FOREIGN KEY → users.id, UNIQUE |
| preferred_cuts | VARCHAR(255) | nullable |

### saved_farms *(join table)*
| Column | Type | Constraints |
|--------|------|-------------|
| buyer_id | BIGINT | FOREIGN KEY → buyers.id |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |

### sellers
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| user_id | BIGINT | FOREIGN KEY → users.id, UNIQUE |
| shop_name | VARCHAR(255) | nullable |
| shop_address | VARCHAR(255) | nullable |
| description | VARCHAR(255) | nullable |
| category | VARCHAR(255) | nullable |
| average_rating | DOUBLE | NOT NULL, default `0.0` |
| total_ratings | INTEGER | NOT NULL, default `0` |

### certifications
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| name | VARCHAR(50) | NOT NULL — `HALAL`, `KOSHER`, `ORGANIC`, `GRASS_FED`, `NON_GMO`, `ANIMAL_WELFARE_APPROVED`, `CONVENTIONAL` |
| issuing_body | VARCHAR(255) | nullable |
| expiry_date | DATE | nullable |

### cow_types
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| breed | VARCHAR(50) | NOT NULL — `WAGYU`, `ANGUS`, `GRASS_FED`, `HERITAGE`, `CONVENTIONAL` |
| description | VARCHAR(255) | nullable |
| price_per_pound | DOUBLE | nullable |
| available_count | INTEGER | nullable |

### cows
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| cow_type_id | BIGINT | FOREIGN KEY → cow_types.id |
| name | VARCHAR(255) | nullable |
| estimated_weight_lbs | DOUBLE | nullable |
| harvest_date | DATE | nullable |
| status | VARCHAR(50) | NOT NULL — `OPEN`, `MATCHED`, `PROCESSING` |

### cow_cuts
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| cow_id | BIGINT | FOREIGN KEY → cows.id |
| match_id | BIGINT | FOREIGN KEY → buyer_matches.id, nullable |
| cut_name | VARCHAR(50) | NOT NULL — `CHUCK`, `NECK`, `RIB`, `SHORT_LOIN`, `SIRLOIN`, `ROUND`, `BRISKET`, `PLATE`, `FLANK`, `SHANK_FRONT`, `SHANK_REAR` |
| side | VARCHAR(10) | NOT NULL — `LEFT` or `RIGHT` |
| status | VARCHAR(50) | NOT NULL — `AVAILABLE` or `CLAIMED` |

> Every cow auto-generates exactly **22 cow_cuts** on creation (11 cut names × 2 sides).

### buyer_matches
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| cow_id | BIGINT | FOREIGN KEY → cows.id |
| buyer_id | BIGINT | FOREIGN KEY → buyers.id |
| status | VARCHAR(50) | NOT NULL — `PENDING`, `CONFIRMED`, `COMPLETED` |

### buyer_groups
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| name | VARCHAR(255) | NOT NULL |
| creator_id | BIGINT | FOREIGN KEY → buyers.id |
| invite_code | VARCHAR(255) | UNIQUE, NOT NULL — 8-char alphanumeric |
| certifications | VARCHAR(255) | Comma-separated, e.g. `HALAL,ORGANIC`, nullable |
| created_at | TIMESTAMP | NOT NULL |

### buyer_group_members
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| group_id | BIGINT | FOREIGN KEY → buyer_groups.id |
| buyer_id | BIGINT | FOREIGN KEY → buyers.id |
| claimed_cuts | VARCHAR(255) | e.g. `Chuck, Rib x2`, nullable |

### group_messages
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| group_id | BIGINT | FOREIGN KEY → buyer_groups.id |
| sender_id | BIGINT | FOREIGN KEY → users.id |
| content | VARCHAR(1000) | NOT NULL |
| sent_at | TIMESTAMP | NOT NULL |

### ratings
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| buyer_id | BIGINT | FOREIGN KEY → buyers.id |
| score | INTEGER | NOT NULL — `1` to `5` |
| created_at | TIMESTAMP | set on insert |

### rating_codes
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| code | VARCHAR(255) | UNIQUE, NOT NULL — format `PRYM-XXXXXX` |
| used | BOOLEAN | NOT NULL — `true` once a buyer submits a rating |
| created_at | TIMESTAMP | set on insert |

### group_seller_associations
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| group_id | BIGINT | FOREIGN KEY → buyer_groups.id, NOT NULL |
| seller_id | BIGINT | FOREIGN KEY → sellers.id, NOT NULL |
| status | VARCHAR(50) | NOT NULL — `PENDING_ASSOCIATION`, `ASSOCIATED`, `PENDING_DISASSOCIATION`, `DISASSOCIATED`, `DENIED`, `CANCELLED` |
| requested_at | TIMESTAMP | NOT NULL — when the group sent the request |
| responded_at | TIMESTAMP | nullable — when the seller approved or denied |
| denied_at | TIMESTAMP | nullable — set on denial, used for 24-hr re-request lockdown |
| disassociation_requested_at | TIMESTAMP | nullable — when the group requested disassociation |
| disassociation_responded_at | TIMESTAMP | nullable — when the seller responded to disassociation |
| seller_note | VARCHAR(500) | nullable — optional message from seller on approve/deny |

> A group may only have one non-terminal record at a time. Terminal statuses are `DISASSOCIATED`, `DENIED`, and `CANCELLED`.

---

## Entity Relationships

```mermaid
classDiagram
    direction LR

    class User {
        -Long id
        -String email
        -String passwordHash
        -Role role
        -String username
        -String firstName
        -String lastName
        -String phoneNumber
        -String zipCode
        -Double latitude
        -Double longitude
        -String city
        -String state
        -String country
        -String profilePicture
        -LocalDateTime createdAt
    }

    class Session {
        -Long id
        -String sessionId
        -LocalDateTime createdAt
        -LocalDateTime expiresAt
    }

    class Buyer {
        -Long id
        -String preferredCuts
    }

    class Seller {
        -Long id
        -String shopName
        -String shopAddress
        -String description
        -String category
        -double averageRating
        -int totalRatings
    }

    class Certification {
        -Long id
        -CertificationType name
        -String issuingBody
        -LocalDate expiryDate
    }

    class CowType {
        -Long id
        -Breed breed
        -String description
        -Double pricePerPound
        -Integer availableCount
    }

    class Cow {
        -Long id
        -String name
        -Double estimatedWeightLbs
        -LocalDate harvestDate
        -CowStatus status
    }

    class CowCut {
        -Long id
        -CutName cutName
        -Side side
        -CutStatus status
    }

    class BuyerMatch {
        -Long id
        -MatchStatus status
    }

    class BuyerGroup {
        -Long id
        -String name
        -String inviteCode
        -String certifications
        -LocalDateTime createdAt
    }

    class BuyerGroupMember {
        -Long id
        -String claimedCuts
    }

    class GroupMessage {
        -Long id
        -String content
        -LocalDateTime sentAt
    }

    class Rating {
        -Long id
        -int score
        -LocalDateTime createdAt
    }

    class RatingCode {
        -Long id
        -String code
        -boolean used
        -LocalDateTime createdAt
    }

    class GroupSellerAssociation {
        -Long id
        -AssociationStatus status
        -LocalDateTime requestedAt
        -LocalDateTime respondedAt
        -LocalDateTime deniedAt
        -LocalDateTime disassociationRequestedAt
        -LocalDateTime disassociationRespondedAt
        -String sellerNote
    }

    User "1" -- "1" Buyer
    User "1" -- "1" Seller
    User "1" -- "*" Session
    User "1" -- "*" GroupMessage : sends
    Buyer "*" -- "*" Seller : savedFarms
    Seller "1" *-- "*" Certification
    Seller "1" *-- "*" CowType
    Seller "1" -- "*" RatingCode
    Seller "1" -- "*" Rating
    Seller "1" -- "*" GroupSellerAssociation
    CowType "1" *-- "*" Cow
    Cow "1" *-- "22" CowCut
    Cow "1" -- "*" BuyerMatch
    Buyer "1" -- "*" BuyerMatch
    BuyerMatch "1" -- "*" CowCut
    Buyer "1" -- "*" BuyerGroup : creates
    BuyerGroup "1" *-- "*" BuyerGroupMember
    BuyerGroup "1" *-- "*" GroupMessage
    BuyerGroup "1" -- "*" GroupSellerAssociation
    Buyer "1" -- "*" BuyerGroupMember
    Buyer "1" -- "*" Rating
```
