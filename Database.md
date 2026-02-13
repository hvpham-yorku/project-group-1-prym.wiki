# Database Schema

## Overview

PRYM uses H2, an embedded SQL database stored at `backend/data/prymdb`.

## Tables

### users

| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO INCREMENT |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| role | VARCHAR(50) | NOT NULL (BUYER or SELLER) |
| username | VARCHAR(255) | UNIQUE, NOT NULL |
| first_name | VARCHAR(255) | NOT NULL |
| last_name | VARCHAR(255) | NOT NULL |
| phone_number | VARCHAR(255) | NOT NULL |
| profile_picture | MEDIUMTEXT | Base64 encoded image |
| created_at | TIMESTAMP | |

### sessions

| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| session_id | VARCHAR(255) | UNIQUE, NOT NULL |
| user_id | BIGINT | FOREIGN KEY → users.id |
| created_at | TIMESTAMP | NOT NULL |
| expires_at | TIMESTAMP | NOT NULL |

### items (placeholder)

| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(255) | NOT NULL |
| description | TEXT | |

## Entity Relationships
```
┌─────────────┐       ┌─────────────┐
│    users    │       │   sessions  │
├─────────────┤       ├─────────────┤
│ id (PK)     │◄──────│ user_id(FK) │
│ email       │       │ session_id  │
│ password    │       │ expires_at  │
│ role        │       └─────────────┘
│ username    │
│ ...         │
└─────────────┘
┌─────────────┐              ┌─────────────┐
│    USER     │              │   SESSION   │
├─────────────┤              ├─────────────┤
│ id (PK)     │◄─────────────│ user_id(FK) │
│ email       │    1    *    │ session_id  │
│ password    │──────────────│ expires_at  │
│ role        │  One-to-Many │ created_at  │
└─────────────┘              └─────────────┘

```