# Customer Loyalty Rewards System (PHP)

A loyalty program for a factory that sells products in boxes. Each box contains a unique single-use code. Customers enter it on the website to earn points and spend points on rewards. The factory owner generates codes, manages rewards and watches for fraud from an owner console.

**Deployed link:** _none yet_ (add one if you host it)

## Features
**Customers:** register/sign in, redeem box codes, see balance, tier and history, claim rewards.
**Factory owner (`/admin`):** dashboard (redemption rate, points issued/spent, pending claims, failed attempts), products and points per box, code batch generation with one-time CSV for printing, code lookup/void, batch void, reward catalogue with stock, claim fulfilment/cancel-refund, customer list (suspend, adjust points), fraud monitor, audit log.

**Anti-fraud in one line:** 80-bit random codes stored only as HMAC hashes, redeemed through an atomic exclusive transaction, with per-customer and per-IP lockouts, voiding, expiry, CSRF/CSP and a full attempt log. Details in [ARCHITECTURE.md](ARCHITECTURE.md).

## Tech stack
PHP 8.1+ (no framework, no Composer), SQLite via PDO, server-rendered templates, plain CSS.

## Setup and run
Requirements: PHP 8.1+ with the `pdo_sqlite` extension.

```bash
git clone <your-repo-url> && cd loyalty-rewards
cp .env.example .env            # then edit: APP_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD
php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"   # paste into APP_SECRET
php bin/setup.php --demo        # creates DB, owner account, sample products/rewards/codes
php -S localhost:8000 -t public
```

- Customer site: http://localhost:8000 (demo user `demo@example.com` / `demo12345`)
- Owner console: http://localhost:8000/admin/login (credentials from your `.env`)
- The demo codes are printed once by `setup.php`; generate more in Admin > Batches.

Run tests: `php tests/run.php` (see [TESTING.md](TESTING.md)).

## Documents
[ASSUMPTIONS.md](ASSUMPTIONS.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [AI_LOG.md](AI_LOG.md) · [TESTING.md](TESTING.md)

## Production notes
Serve over HTTPS behind Apache/Nginx pointing at `public/`, set `APP_ENV=production` and a real `APP_SECRET` (the app refuses to start without one), keep `storage/` outside the web root or deny access to it, and back up the SQLite file. **Never change `APP_SECRET` after printing codes** - existing codes would stop validating.
