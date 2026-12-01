# Architecture

## Stack and why

| Layer | Choice | Reason |
|-------|--------|--------|
| Language | **PHP 8.1+** (no framework, no Composer packages) | Requested by the client brief; zero dependencies means anyone can run it. |
| Database | **SQLite** via PDO, WAL mode | Single file, no server. `BEGIN IMMEDIATE` transactions serialise writers, which is exactly what stops double redemption. |
| Front end | Server-rendered PHP templates + one CSS file | No build step; the strict Content-Security-Policy (`default-src 'self'`) works because there is no inline JS/CSS. |
| Tests | Small self-contained runner (`tests/run.php`) | No PHPUnit install needed; uses an in-memory DB. |

## Code layout

```
public/index.php     front controller + routes (customer and /admin)
src/config.php       .env loader, APP_SECRET
src/db.php           PDO, schema bootstrap, tx() helper (BEGIN IMMEDIATE), audit()
src/codes.php        generate, hash, redeem (atomic), lockout, void
src/rewards.php      points ledger, reward claims, adjustments, dashboard stats
src/auth.php         registration, password verification
src/helpers.php      session, CSRF, flash, rendering
src/views/*.php      templates
database/schema.sql  the data model
bin/setup.php        creates owner account (+ demo data)
```

## Data model

```mermaid
erDiagram
    PRODUCTS ||--o{ BATCHES : "printed as"
    BATCHES  ||--o{ CODES : contains
    CUSTOMERS ||--o{ CODES : "redeems (redeemed_by)"
    CUSTOMERS ||--o{ POINTS_LEDGER : owns
    CUSTOMERS ||--o{ REWARD_CLAIMS : makes
    REWARDS  ||--o{ REWARD_CLAIMS : "claimed as"
    CUSTOMERS ||--o{ ATTEMPTS : "tries codes"
    PRODUCTS { int id PK  text sku UK  int points }
    BATCHES  { int id PK  int product_id FK  int points "snapshot"  text expires_at  text status }
    CODES    { int id PK  int batch_id FK  text code_hash UK "HMAC, never plaintext"  text status  int redeemed_by FK }
    POINTS_LEDGER { int id PK  int customer_id FK  int delta "append-only"  text reason }
    REWARDS  { int id PK  text name  int cost  int stock "NULL = unlimited" }
    REWARD_CLAIMS { int id PK  int cost  text status "pending/fulfilled/cancelled" }
    ATTEMPTS { int id PK  text ip  text code_hash  text outcome }
    ADMINS   { int id PK  text email UK }
    AUDIT_LOG { int id PK  text actor  text action }
```

Key decisions:
- **Balance is derived** (`SUM(delta)` over an append-only ledger), never stored, so it cannot drift or be edited silently. Refunds and adjustments are new rows.
- **Only `code_hash` is stored.** The plaintext exists only in the one-time CSV download.
- **Every attempt is logged** in `attempts`, which feeds both rate limiting and the owner's fraud screen.

## Redemption flow (the core of the fraud defence)

```mermaid
sequenceDiagram
    participant C as Customer browser
    participant S as PHP app
    participant D as SQLite
    C->>S: POST /redeem (code, CSRF token)
    S->>D: count recent failures (customer + IP)
    alt locked out
        S-->>C: "Too many attempts" (logged as locked)
    else allowed
        S->>S: normalise + HMAC(code)
        S->>D: BEGIN IMMEDIATE
        S->>D: SELECT code JOIN batch WHERE code_hash = ?
        alt missing / used / void / expired
            S->>D: INSERT attempt(outcome)
            S-->>C: error message
        else valid
            S->>D: UPDATE codes SET redeemed ... WHERE id=? AND status='unused'
            Note over S,D: rowCount must be 1, otherwise another request won the race
            S->>D: INSERT ledger(+points), INSERT attempt(success)
            S->>D: COMMIT
            S-->>C: "You earned N points"
        end
    end
```

## How the three required questions are answered

| Question | Answer |
|----------|--------|
| How does a customer prove they bought a product? | Unique code printed inside the box, entered while signed in. Only the factory can create codes. |
| How are fraud and reuse prevented? | Single-use enforced by an atomic `UPDATE ... WHERE status='unused'` in an exclusive transaction; 80-bit random codes; hashed storage; per-customer and per-IP lockout; batch/code voiding and expiry; CSRF tokens, secure sessions, CSP; audit log; fraud screen for the owner. |
| How does the owner view, manage and monitor? | `/admin`: dashboard (redemption rate, points issued/spent, pending claims, failed attempts), products, batch generation + CSV, code lookup/void, reward catalogue, claim fulfilment, customer list (suspend, adjust points), fraud monitor, audit log. |

## Known limitations
No email verification or password reset; one admin role; SQLite limits to a single server; physical theft of boxes is out of scope (see ASSUMPTIONS.md #14).
