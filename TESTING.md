# Testing

## Automated tests
Requires PHP 8.1+ with `pdo_sqlite`. No other dependencies.

```bash
php tests/run.php
```

Uses an in-memory SQLite DB and a test secret, so it never touches real data. It covers 24 scenarios: code format and uniqueness, hash-only storage, single use, second customer blocked, messy input, invalid/void/expired codes, lockout (and that successful redemptions don't count), suspended users, reward claims (points, stock, inactive, refund on cancel), manual adjustments, registration/login, and dashboard/fraud queries.

**Result:** _Not yet recorded - run the command and paste the final line here (e.g. "NN checks passed, 0 failed")._ The author's sandbox had no PHP, so this has not been executed by the AI.

## Manual test plan (end-to-end through the browser)

Setup: `cp .env.example .env`, edit it, `php bin/setup.php --demo`, `php -S localhost:8000 -t public`.

| # | Steps | Expected | Result |
|---|-------|----------|--------|
| 1 | Register at `/register` | Lands on dashboard with 0 points | _fill in_ |
| 2 | Enter a demo code printed by setup | "You earned 50 points", balance 50 | |
| 3 | Enter the same code again | "already been used", balance unchanged | |
| 4 | Sign in as a second customer, enter the same code | Rejected, no points | |
| 5 | Enter lowercase/with spaces a fresh code | Accepted | |
| 6 | Enter 5 wrong codes, then a valid one | Locked-out message; valid code rejected until timeout | |
| 7 | Admin login `/admin/login` | Dashboard shows counts | |
| 8 | Admin > Batches > generate 10 codes with expiry | CSV downloads once; second visit to download URL says nothing pending | |
| 9 | Admin > Batches > Void unused | Remaining codes rejected for customers | |
| 10 | Admin > Codes > look up a redeemed code | Shows redeemer email and time | |
| 11 | Customer claims a reward with enough points | Points drop; claim appears as pending | |
| 12 | Admin > Claims > Cancel & refund | Points returned, stock restored | |
| 13 | Admin > Fraud | Failed attempts from steps 3-6 listed | |
| 14 | Submit any form with the `_csrf` field removed (browser dev tools) | HTTP 419 | |
| 15 | Open `/admin` while signed out | Redirects to `/admin/login` | |
| 16 | **Concurrency:** two terminals run `curl` POSTs for the same code at the same moment (two sessions) | Exactly one success | |
