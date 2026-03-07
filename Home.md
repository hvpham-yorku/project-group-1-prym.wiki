# PRYM - Farm Marketplace

Welcome to the PRYM project wiki! This application connects cow farm sellers with buyers through a group buying marketplace.

---

## Quick Links

- [Project Setup](Setup)
- [Architecture](Architecture)
- [Packages & Source Files](Packages)
- [API Endpoints](API-Endpoints)
- [Database Schema](Database)
- [Database Design](Database-design)
- [ITR2 Changes](ITR2-Changes)
- [Testing](Testing)

---

## Team Members

- Sufyan Serdah
- Jacob Kavanagh
- Harleen Kaur
- Katelyn Hopkins

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19 + Vite 7 |
| Backend | Spring Boot 4.0.2 |
| Database (Production) | PostgreSQL 14+ |
| Database (Unit Tests) | H2 In-Memory (stub) |
| Authentication | Session-based with cookies |
| Testing | JUnit 5 + Mockito + MockMvc |

---

## How to Run

See the [Setup](Setup) page for detailed instructions.

---

## ITR2 Highlights

### Major Changes
- Migrated from H2 file-based database to **PostgreSQL** as the persistent storage engine
- Added **group buying feature** — buyers can create/join groups and claim specific cow cuts
- Added **cow and cut management** — sellers can list cow types, individual cows, and the system auto-generates 22 cuts per cow
- Added **certification management** — sellers can manage farm certifications (Halal, Organic, Kosher, etc.)
- Added **farm listings** — all authenticated users can browse farms and view detailed farm pages
- Added **profile editing** for both buyers and sellers via an edit account modal
- Redesigned **seller dashboard** to directly show the seller's own farm listing
- Organized tests into explicit `unit/` and `integration/` folders
- Added **integration tests** that run against real PostgreSQL with automatic rollback