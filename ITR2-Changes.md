
## Major Changes in ITR2

### Source Code Structure Changes
- **Migrated from H2 file-based database to PostgreSQL** as the persistent storage engine. H2 is retained as a stub for unit tests.
- **Added integration test infrastructure** with a separate `application-integration.properties` profile that runs tests against real PostgreSQL.
- **Organized test folders** into explicit `unit/service/`, `unit/controller/`, and `integration/` packages.
- **Added new entity classes:** `CowType`, `Cow`, `CowCut`, `BuyerMatch`, `BuyerGroup`, `BuyerGroupMember`, `Certification`, and `Item`, along with their corresponding repositories, services, and controllers.
- **Added `SecurityConfig` role-based access control:** `/api/buyer/**` restricted to BUYER role, `/api/seller/**` restricted to SELLER role, with a special exception for `/api/seller/all` (farm listings visible to all authenticated users).
- **Added `SessionFilter`** as a custom authentication filter that validates `SESSION_ID` cookies before Spring Security's default filter.
- **Added data initializer classes** (`BuyerDataInitializer`, `SellerDataInitializer`) that seed default test accounts on startup.

### System Behaviour Changes
- **Group Buying feature:** Buyers can now create groups, browse/join existing groups, claim specific cow cuts within a group using an interactive cow diagram, and leave groups. Cut validation ensures no conflicts between group members (each cut has max 2 slots — left and right sides).
- **Farm Listings:** All authenticated users can browse farm listings. Each listing links to a detailed farm page showing the seller's information, certifications, and cow types.
- **Cow & Cut Management:** Sellers can define cow types (breed, price per pound, available count), add individual cows, and the system auto-generates 22 CowCut records per cow (11 cuts × 2 sides).
- **Certification Management:** Sellers can add, view, and delete certifications (Halal, Kosher, Organic, Grass-Fed, Non-GMO, Animal Welfare Approved, Conventional).
- **Profile Editing:** Both buyers and sellers can now update their profile information (name, phone number, email, username, profile picture) through an edit account modal.
- **Seller Dashboard** was simplified — it now directly shows the seller's own farm listing rather than a separate dashboard view, since sellers only need to manage their own farm.

---

## User Stories

### Big User Stories (ITR2)

| # | Big Story | Priority | Status |
|---|-----------|----------|--------|
| 1 | As a buyer, I want to browse farm listings so I can find sellers that match my preferences | High | Completed |
| 2 | As a buyer, I want to create/join a group to collectively purchase a cow | High | Completed |
| 3 | As a buyer, I want to select specific cuts within my group so I only pay for what I want | High | Completed |
| 4 | As a seller, I want to manage my farm listing so buyers can see my offerings | High | Completed |
| 5 | As a seller, I want to manage certifications so buyers can trust my products | Medium | Completed |
| 6 | As a seller, I want to list cow types and individual cows for buyers to purchase | Medium | Completed |
| 7 | As a buyer, I want group chat with my group members | Medium | Moved to ITR3 |
| 8 | As a buyer, I want to communicate with farms directly | Medium | Moved to ITR3 |
| 9 | As a user, I want to edit my account information after signing up | Medium | Completed |

### Detailed User Stories (ITR2)

| Story | Estimate | Actual | Assigned To |
|-------|----------|--------|-------------|
| Show farm listings page with all farms | 1 day | 1 day | Katelyn |
| View individual farm listing with details | 0.5 day | 0.5 day | Katelyn |
| Integrate farm listings into dashboard | 30 min | 20 min | Katelyn |
| View farm details and ratings | 1 day | 1 day | Katelyn |
| Farm listing tests | 1 day | 0.5 day | Katelyn |
| Create a buyer group | 1 day | 1 day | Jacob |
| Show groups with matching preferences | 1 day | 1 day | Jacob |
| Search for a group | 0.5 day | 0.5 day | Jacob |
| View group details page | 1 day | 1 day | Jacob |
| Join/leave a group | 0.5 day | 0.5 day | Jacob |
| Group creation tests | 1 day | 1 day | Jacob |
| General user profile modification | 0.5 day | 0.5 day | Harleen |
| Basic UI decorations | 0.5 day | 0.5 day | Harleen |
| Group chat with group members | 2 days | — | Sufyan (moved to ITR3) |
| Manage group chat settings | 1 day | — | Sufyan (moved to ITR3) |
| Communication with farms | 1.5 days | — | Sufyan (moved to ITR3) |
| Group chat tests | 1 day | — | Sufyan (moved to ITR3) |

---

## Plan Violations

The following changes were made to the original ITR1 plan:

1. **Lost a team member during reading week.** One member (Shayan) left the team, which required redistributing user stories and moving some features to ITR3.
2. **Group chat, chat settings, and farm communication moved to ITR3.** These were originally assigned to Sufyan for ITR2 but were deprioritized after the team size reduction. The group buying and cut selection features were prioritized instead since they are more central to the application's core value proposition.
3. **Seller dashboard redesigned.** Instead of a separate dashboard page, the seller dashboard now directly shows the seller's own farm listing page (editable). This was a simplification decision — sellers only need to see and manage their own farm.

---

## Unresolved Issues

- **Group chat** is not yet implemented. This is planned for ITR3.
- **Direct messaging between buyers and farms** is not yet implemented. Planned for ITR3.
- **Buyer-to-seller matching algorithm** is partially modeled (BuyerMatch entity exists) but the automated matching workflow is not yet connected to the group buying flow. Planned for ITR3.
- **Rating system** for farms is partially designed but not fully integrated into the farm listing page.
- **Cow cut prices** are currently set at the CowType level (price per pound). Individual cut-level pricing is not yet supported.
