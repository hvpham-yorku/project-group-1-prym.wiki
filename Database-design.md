# Database Design

PRYM uses **PostgreSQL** as its persistent database. Hibernate (`ddl-auto=update`) auto-creates and manages all tables.

---

## Tables

| Table | Description |
|-------|-------------|
| `users` | Login accounts for all buyers and sellers |
| `sessions` | Active login sessions (cookie-based auth) |
| `buyers` | Buyer-specific profile data (preferred cuts) |
| `sellers` | Seller/farm profile data (shop name, address, description, rating) |
| `saved_farms` | Join table — buyer's bookmarked farms |
| `certifications` | Farm certifications (Halal, Organic, etc.) |
| `cow_types` | Breeds and pricing defined by sellers |
| `cows` | Individual cows listed by sellers |
| `cow_cuts` | The 22 cuts auto-generated per cow (11 cuts × 2 sides) |
| `buyer_matches` | Buyer-to-cow matching records |
| `buyer_groups` | Group buying groups created by buyers |
| `buyer_group_members` | Membership and claimed cuts per group |
| `group_messages` | Chat messages within a buyer group |
| `ratings` | Buyer-submitted ratings for sellers (score 1–5) |
| `rating_codes` | One-time codes sellers generate to request a rating |
| `group_seller_associations` | Lifecycle of group ↔ seller association requests |

---

## Dependency Injection & DB Switching

PRYM uses Spring's built-in dependency injection to switch between real and stub databases. All repositories extend the `JpaRepository` interface — Spring auto-generates the implementation at runtime based on which datasource is configured.

**To switch between databases, change one line** in `application.properties`:

| Mode | Config File | Datasource URL |
|------|-------------|----------------|
| **Real DB** (PostgreSQL) | `src/main/resources/application.properties` | `jdbc:postgresql://localhost:5432/prymdb` |
| **Stub DB** (H2 in-memory) | `src/test/resources/application.properties` | `jdbc:h2:mem:testdb` |
| **Integration Tests** (PostgreSQL) | `src/test/resources/application-integration.properties` | `jdbc:postgresql://localhost:5432/prymdb` |

The repository interfaces (e.g. `UserRepository`, `BuyerRepository`) serve as the **common interface** between the real and stub databases. No service or controller code changes when switching — only the Spring profile / properties file changes.
