# Assumptions

The brief leaves many gaps. Each one is listed below with the option I chose and why.

| # | Gap in the brief | What I assumed | Why |
|---|------------------|----------------|-----|
| 1 | How does a customer prove a purchase? | Every box has a **unique, single-use code printed inside** (under a tamper-evident flap / scratch panel). The customer types it into the website. | Needs no hardware, works for any retailer, and the factory controls the only source of codes. Printing inside the box means someone must buy the box (or open it in a shop) to see it. |
| 2 | Who generates codes? | The factory owner, in the admin console: pick a product, a quantity, and an optional expiry date. The system gives back a CSV **once** for the printing line. | The factory is the single trusted issuer. |
| 3 | Code format | 16 characters from a 32-symbol alphabet with no `0/O/1/I` (80 bits of randomness), shown as `XXXX-XXXX-XXXX-XXXX`. Input is case-, space- and dash-insensitive. | 80 bits cannot be guessed; the reduced alphabet avoids typos when reading printed text. |
| 4 | Are codes stored in plain text? | No. Only an HMAC-SHA256 (keyed with `APP_SECRET`) is stored. | A database leak must not hand out free points. The key stops attackers from precomputing hashes. Trade-off: if `APP_SECRET` changes, old codes stop working. |
| 5 | Does a customer need an account? | Yes: email + password. | Points must belong to someone, and per-customer rate limiting and fraud review need an identity. |
| 6 | Email verification / password reset | **Not built.** | Needs an email service. Listed under limitations. |
| 7 | What are "rewards"? | Points per box (set per product) that customers spend on a reward catalogue (physical items or experiences). The factory fulfils them manually. | Simple and fits a factory; no payment or shipping integration needed. |
| 8 | Do points expire? | No. Codes can expire (optional per batch), points cannot. | Keeps the first version simple and customer-friendly. |
| 9 | Tiers | Bronze / Silver (300 lifetime purchase points) / Gold (1000). Cosmetic only. | A light loyalty touch; thresholds are constants in `src/rewards.php`. |
| 10 | Product points change later | A batch **snapshots** the points when it is created. Editing a product affects only future batches. | Prevents printed boxes changing value after the fact. |
| 11 | Stolen or leaked batch | Owner can void a whole batch or one code. Redeemed codes are unaffected. | The realistic response to a leaked print run. |
| 12 | Claim cancelled | Cancelling a pending claim refunds the points and returns stock. | Fair handling when stock runs out or a customer asks. |
| 13 | Admin accounts | A single owner role, created via CLI (`bin/setup.php`) from `.env`. No self-signup for admins. | Avoids an admin-registration attack surface. |
| 14 | Fraud scope | We stop reuse, guessing, scripted brute force, and tampering (CSRF). We **cannot** stop someone physically stealing boxes or photographing codes in a shop. | Physical-world fraud needs packaging measures (tamper-evident flaps); documented as a residual risk. |
| 15 | Rate limits | 5 failed code attempts per customer and 20 per IP within 15 minutes triggers a lockout. Sign-in is limited to 10 failures per IP per 10 minutes. Configurable in `.env`. | Makes brute-forcing the code space infeasible. |
| 16 | Time zone | Everything stored and shown in UTC. Batch expiry dates are valid through 23:59:59 UTC of that day. | One unambiguous clock. |
| 17 | Database | SQLite file (PDO). | Zero setup for reviewers; one-file backups. Schema is plain SQL and portable to MySQL/Postgres. |
| 18 | Scale | Hundreds of thousands of codes and a few hundred concurrent users. | SQLite with WAL handles this; beyond it, move to MySQL/Postgres. |
| 19 | Language / currency | English UI, points not money. | Out of scope. |
| 20 | Hosting | Built to run with `php -S` for the demo; production should use Apache/Nginx + HTTPS. | The session cookie is marked `Secure` automatically when HTTPS is used. |
