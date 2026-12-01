# AI Log

> Tool used: Claude (Anthropic) in the claude.ai chat, with a sandbox for writing files and running git.
> Entries below are the real interactions from building this project. Add your own prompts/decisions
> (and re-run the tests yourself) before submitting - you must be able to explain every part.

## 1. Kickoff - prompt
**Prompt:** Uploaded `Assignment_2.pdf` and wrote "create the project using PHP".
**What the AI did:** Chose a dependency-free PHP 8 + SQLite design and listed the decisions that mattered: how purchase is proven (code inside the box), how reuse is prevented (single-use + atomic claim), and what the owner sees (admin console).
**My decision / review:** Accepted the code-in-box approach; every assumption it made was written to `ASSUMPTIONS.md` rather than left implicit.

## 2. Design prompt - storing codes safely
**Question to the AI:** "How should reward codes be stored so a database leak doesn't give away points?"
**Outcome:** Store only `HMAC-SHA256(code, APP_SECRET)`; show the plaintext once in a CSV. Trade-off documented in ASSUMPTIONS #4 (rotating the secret invalidates unredeemed codes).

## 3. Design prompt - preventing double redemption
**Question:** "What stops two people redeeming the same code at the same instant?"
**Outcome:** One exclusive transaction (`BEGIN IMMEDIATE`) plus `UPDATE ... WHERE status='unused'` and a check that exactly one row changed. Covered by `tests/run.php`, though a true parallel-request test is still a manual step (see TESTING.md).

## 4. AI was WRONG - shell brace expansion silently failed
**What happened:** The AI ran `mkdir -p dir/{public,src/views,...}` in `/bin/sh` (dash), which does not expand braces. It created one literal folder named `{public,src` and the following `cat > database/schema.sql` failed with "Directory nonexistent". It then **committed anyway**, so the first commit message said "schema" but the commit contained no schema.
**How it was noticed:** The error text in the tool output, and an `ls -a` that listed a strange `{public,src` entry.
**Fix:** Deleted the stray folder, created directories explicitly, wrote the schema, and committed it as its own commit. Lesson: check each command's output before committing, and avoid bash-only syntax in `sh`.

## 5. AI was WRONG - assumed PHP was installed
**What happened:** The AI planned to run the tests in its sandbox, but `php -v` returned "not found" and no package could be installed (no network).
**How it was noticed:** The failing `php -v` check at the start.
**Impact / fix:** The code and tests were written without being executed by the AI. It said so plainly instead of claiming a pass. **You must run `php tests/run.php` and the manual plan in TESTING.md and record the results before submitting.**

## 6. AI was WRONG - expiry date bug caught in self-review
**What happened:** The first version of `create_batch` stored a date-only expiry such as `2026-12-31`. The redemption check parses it as midnight at the *start* of that day, so a batch "expiring on the 31st" died a day early.
**How it was noticed:** Re-reading the redemption code against the ASSUMPTIONS table before writing tests.
**Fix:** Date-only values get `23:59:59` appended (UTC). Two tests lock the behaviour in: "expired batch blocks redemption" and "future expiry still works (valid through end of day)".

## 7. AI was WRONG (potential bug avoided) - fragile rollback check
**What happened:** The first `tx()` helper used `PDO::inTransaction()` to decide whether to roll back, but the transaction was opened with a raw `BEGIN IMMEDIATE` statement, which some PHP/PDO versions don't track reliably.
**Fix:** Always attempt `ROLLBACK` inside its own try/catch. (Found in self-review, not by a failing test - re-verify under your PHP version.)

## 8. Review prompt - security checklist
**Question:** "List ways the redeem form can be attacked."
**Outcome:** CSRF (token on every POST), session fixation (`session_regenerate_id` on login), XSS (`e()` on all output + CSP), account enumeration (one generic login error, constant-time verify), brute force (lockouts). Remaining gaps listed in ARCHITECTURE.md limitations.
