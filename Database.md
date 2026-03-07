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
| profile_picture | TEXT | Base64 encoded image, nullable |
| created_at | TIMESTAMP | |

### sessions
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| session_id | VARCHAR(255) | UNIQUE, NOT NULL |
| user_id | BIGINT | FOREIGN KEY → users.id |
| created_at | TIMESTAMP | NOT NULL |
| expires_at | TIMESTAMP | NOT NULL |

### buyers
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| user_id | BIGINT | FOREIGN KEY → users.id, UNIQUE |
| preferred_cuts | VARCHAR(255) | |
| quantity | VARCHAR(255) | |

### sellers
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| user_id | BIGINT | FOREIGN KEY → users.id, UNIQUE |
| shop_name | VARCHAR(255) | |
| shop_address | VARCHAR(255) | |
| description | VARCHAR(255) | |
| category | VARCHAR(255) | |

### certifications
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| name | VARCHAR(50) | NOT NULL — `HALAL`, `KOSHER`, `ORGANIC`, `GRASS_FED`, `NON_GMO`, `ANIMAL_WELFARE_APPROVED`, `CONVENTIONAL` |
| issuing_body | VARCHAR(255) | |
| expiry_date | DATE | |

### cow_types
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| seller_id | BIGINT | FOREIGN KEY → sellers.id |
| breed | VARCHAR(50) | NOT NULL — `WAGYU`, `ANGUS`, `GRASS_FED`, `HERITAGE`, `CONVENTIONAL` |
| description | VARCHAR(255) | |
| price_per_pound | DOUBLE | |
| available_count | INTEGER | |

### cows
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| cow_type_id | BIGINT | FOREIGN KEY → cow_types.id |
| name | VARCHAR(255) | |
| estimated_weight_lbs | DOUBLE | |
| harvest_date | DATE | |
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
| certifications | VARCHAR(255) | Comma-separated, e.g. `HALAL,ORGANIC` |
| created_at | TIMESTAMP | NOT NULL |

### buyer_group_members
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| group_id | BIGINT | FOREIGN KEY → buyer_groups.id |
| buyer_id | BIGINT | FOREIGN KEY → buyers.id |
| claimed_cuts | VARCHAR(255) | e.g. `Chuck, Rib x2`, nullable |

### items
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| name | VARCHAR(255) | NOT NULL |
| description | TEXT | |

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
        -String quantity
    }

    class Seller {
        -Long id
        -String shopName
        -String shopAddress
        -String description
        -String category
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
        -String certifications
        -LocalDateTime createdAt
    }

    class BuyerGroupMember {
        -Long id
        -String claimedCuts
    }

    class Item {
        -Long id
        -String name
        -String description
    }

    User "1" -- "1" Buyer
    User "1" -- "1" Seller
    User "1" -- "*" Session
    Seller "1" *-- "*" Certification
    Seller "1" *-- "*" CowType
    CowType "1" *-- "*" Cow
    Cow "1" *-- "22" CowCut
    Cow "1" -- "*" BuyerMatch
    Buyer "1" -- "*" BuyerMatch
    BuyerMatch "1" -- "*" CowCut
    Buyer "1" -- "*" BuyerGroup : creates
    BuyerGroup "1" *-- "*" BuyerGroupMember
    Buyer "1" -- "*" BuyerGroupMember
```
