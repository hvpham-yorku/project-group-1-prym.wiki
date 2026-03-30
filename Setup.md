# Project Setup

## Requirements

### Backend
- Java 17+
- Maven (use the included `mvnw` wrapper — no separate install needed)
- PostgreSQL 14+

### Frontend
- Node.js 18+
- npm

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/hvpham-yorku/project-group-1-prym.git
cd project-group-1-prym
```

### 2. Set Up the Database
Before starting the backend, you need PostgreSQL running with a database called `prymdb`.

See **[database/README.md](database/README.md)** for full setup instructions.

Quick summary:
1. Install PostgreSQL — set the `postgres` user password to `PRYM2026#1`
2. Open SQL Shell (psql) and run:
```sql
CREATE DATABASE prymdb;
```

### 3. Start the Backend

Open a terminal in the project root:
```bash
cd backend

# Windows
.\mvnw spring-boot:run

# Mac / Linux
./mvnw spring-boot:run
```

Wait until you see:
```
Started BackendApplication in X.XXX seconds
```

Backend runs on: http://localhost:8080

> On first startup, Hibernate automatically creates all database tables. No manual SQL scripts needed.
> Default test accounts (buyers and sellers) are also created automatically.

### 4. Start the Frontend

Open a **second terminal** in the project root:
```bash
cd uiserver
npm install
npm run dev
```

Frontend runs on: http://localhost:5173

---

## Default Test Accounts

| Role | Email | Password |
|------|-------|----------|
| Buyer | buyer1@test.com | buyerPass1 |
| Buyer | buyer2@test.com | buyerPass2 |
| Seller | seller1@test.com | sellerPass1 |
| Seller | seller2@test.com | sellerPass2 |

---

## Updating an Existing Installation

If you already have the project running but pulled new changes and things are broken, your database schema is likely out of date. Hibernate uses `ddl-auto=update`, which adds new columns and tables automatically — but it does **not** drop or rename old ones. Some updates require a clean reset.

### Option A — Full Reset (recommended)

Wipes all data and lets Hibernate rebuild the schema from scratch.

1. Open SQL Shell (psql) and run:
```sql
DROP DATABASE prymdb;
CREATE DATABASE prymdb;
```

2. Restart the backend:
```bash
cd backend
.\mvnw spring-boot:run   # Windows
./mvnw spring-boot:run   # Mac / Linux
```

Hibernate will recreate all tables and re-seed the default test accounts automatically.

### Option B — Pull New Dependencies

If the backend starts but crashes or behaves unexpectedly after a `git pull`, dependencies may have changed:

```bash
# Backend — force Maven to re-download dependencies
cd backend
.\mvnw clean install   # Windows
./mvnw clean install   # Mac / Linux

# Frontend — reinstall npm packages
cd uiserver
npm install
```

### Signs You Need a Schema Reset

| Symptom | Likely Cause |
|---------|--------------|
| `column "xyz" of relation "table" does not exist` | New column added, old DB doesn't have it |
| `Large Objects may not be used in auto-commit mode` | Old BYTEA/LOB column type conflict |
| `ERROR: relation "table_name" does not exist` | New table added, Hibernate didn't create it cleanly |
| Startup hangs or silently fails after a pull | Dependency or schema mismatch |
| Test accounts missing on startup | Seeder ran before tables were ready — reset and restart |

When in doubt, **Option A (full reset) is always safe** — it takes under a minute and guarantees a clean state.

---

## Running Tests

### Unit Tests (no database required — uses H2 in-memory)
```bash
cd backend
./mvnw test
```

### Integration Tests (requires PostgreSQL to be running)
```bash
cd backend
./mvnw test "-Dspring.profiles.active=integration"
```

> Make sure the backend is **not** already running when you run integration tests.

---

## Troubleshooting

### "mvn not recognized"
Use the Maven wrapper instead: `.\mvnw` (Windows) or `./mvnw` (Mac/Linux)

### Backend fails to start — "Connection refused" or "prymdb does not exist"
PostgreSQL is not running or the database hasn't been created yet. Follow the steps in `database/README.md`.

### Backend fails to start — "Large Objects may not be used in auto-commit mode"
Your database has old data from before the schema fix. Drop and recreate the database:
```sql
DROP DATABASE prymdb;
CREATE DATABASE prymdb;
```
Then restart the backend.
if errors presist, navigate to application.properties in backend/src/main/resources and change
```bash
spring.jpa.hibernate.ddl-auto=update to 
spring.jpa.hibernate.ddl-auto=create
```
### Port already in use
- Backend (8080): stop any other Spring Boot instances — run `taskkill /F /IM java.exe /T` on Windows
- Frontend (5173): Vite will automatically try the next available port (5174, 5175, etc.)
