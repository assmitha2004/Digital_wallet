# PayLedger: questions and answers

Short, honest answers to the questions people ask about this project, from "what does it do?" to
"how would you scale it?". [`DESIGN.md`](DESIGN.md) explains each decision in depth. This page is the
quick version: each answer is meant to be said out loud in under a minute.

---

## 1. The project in 30 seconds

> PayLedger is a full-stack digital wallet. Users sign up, add money, send money to each other by email
> and see their history. The interesting part is the backend: every payment is one MySQL transaction
> that locks both wallets in a fixed order, checks the balance only after the lock is held, and writes a
> double-entry ledger. Every payment request also carries an idempotency key. So money can't be
> double-spent, duplicated by a retry, or lost, and I prove it with concurrency tests that run
> against real MySQL in CI.

**Stack:** React (Vite) · Node.js + Express · MySQL 8 (InnoDB) via `mysql2` · Zod · JWT + bcrypt ·
Vitest + Supertest · Docker · GitHub Actions · deployed on Vercel with TiDB Cloud.

---

## 2. What the user can do

| Feature | Endpoint | Rules |
|---|---|---|
| Register / log in | `POST /api/auth/register`, `/login` | bcrypt hash, JWT valid for 2 h, 10 login tries per 15 min per IP |
| Add money (simulated gateway) | `POST /api/wallet/topups` | up to ₹50,000 per top-up |
| Send money by email | `POST /api/transfers` | up to ₹1,00,000 per transfer, ₹2,00,000 per day (India time) |
| History | `GET /api/wallet/activity` | newest first, cursor pagination |
| Prove the balance | `GET /api/wallet/verify` | balance = sum of ledger entries |

---

## 3. One transfer, start to finish

1. **Express middleware**: `requireAuth` reads the user id from the JWT, `requireIdempotencyKey` checks the
   header, and Zod validates the body and turns `"250.50"` into `25050` paise.
2. **`runIdempotent`** opens one DB transaction and `INSERT`s the key. If the key is a duplicate, it replays the saved response and stops.
3. **`transfer`** finds the recipient and rejects a transfer to yourself or to an unknown email.
4. Both wallets are locked with **`SELECT … FOR UPDATE`, lower id first**.
5. **With the locks held**, it checks the balance, the per-transfer limit and the daily limit.
6. **`postTransaction`** updates both balances and inserts 1 `transactions` row plus 2 `ledger_entries` (DEBIT + CREDIT).
7. The response is saved on the idempotency key, then **`COMMIT`**. Everything is saved, or nothing is.

---

## 4. Questions about correctness

**Q: Why store money as integer paise?**
Floats can't represent 0.1 exactly (`0.1 + 0.2 = 0.30000000000000004`). Amounts arrive as strings, are parsed
with a regex (at most 2 decimals) and become `BIGINT` paise without any decimal maths. JavaScript numbers are
exact up to 2^53, which is about ₹90 lakh crore, far above any limit here.

**Q: What is a double-entry ledger and why use it?**
Every movement writes a DEBIT on one wallet and a CREDIT of the same amount on another, in the same
transaction. Money only moves; it is never created or destroyed. `wallets.balance_paise` is a cache; the
ledger is the source of truth. `npm run reconcile` checks every wallet against its ledger, checks that every
transaction has exactly 2 matching entries, and checks that all balances add up to 0.

**Q: Why do all balances add up to 0?**
Top-ups come *from* a SYSTEM wallet (id 1), the only wallet allowed to go negative. Its negative balance equals
all the money users have added. The ledger is closed, so the total is always 0.

**Q: What is the race condition, and how do you stop it?**
Two ₹60 transfers from a ₹100 wallet both read ₹100, both pass the check, and both send. I lock the wallet row with
`SELECT … FOR UPDATE`; the second request waits until the first commits, then sees ₹40 and is refused. The
key point is that the **check happens after the lock**. `npm run race-demo` measures it: without the lock, 50 of 50
₹10 transfers were accepted from a ₹100 wallet (₹440 created from nothing). With it, exactly 10 were accepted.

**Q: Why not a single `UPDATE … SET balance = balance - ? WHERE id = ? AND balance >= ?`?**
That is also safe and a good answer for a plain debit. I use `FOR UPDATE` because a transfer does several checks
(balance and daily limit) and records the balance-after in the ledger, so it needs a stable view of the row for
the whole transaction. The trade-off is holding the lock a little longer.

**Q: What is a deadlock and how do you avoid it?**
A→B locks A and waits for B; B→A locks B and waits for A. Neither can continue. I always lock the **lower wallet
id first**, so a cycle of waiting can't form. In the race demo, "sender first" gave 50 deadlocks in 100 opposite
transfers, while "lower id first" gave 0. If InnoDB still reports `ER_LOCK_DEADLOCK` or a lock-wait timeout,
`withRetry` reruns the whole transaction up to 3 times. That is safe because the aborted transaction wrote nothing.

**Q: Why is the daily limit checked after the lock too?**
Two transfers at once could both see "under the limit". The sender's wallet lock means only one transfer per
sender runs at a time, so the `SUM` over today's transfers is accurate. The `(from_wallet_id, type, created_at)`
index makes that query cheap.

**Q: What if the app has a bug and tries to overdraw a wallet?**
MySQL rejects it: `CHECK (kind = 'SYSTEM' OR balance_paise >= 0)`. There are also checks for a positive amount and
for different from/to wallets. The database is the last line of defence, and a test proves the constraint fires.

**Q: What isolation level does this run at?**
InnoDB's default, REPEATABLE READ. A plain `SELECT` reads a snapshot, but `SELECT … FOR UPDATE` is a *locking read*:
it reads the latest committed row and locks it. That is why the balance must be read with `FOR UPDATE` and not a plain `SELECT`.

---

## 5. Questions about idempotency

**Q: What problem does it solve?**
The server takes the payment but the response is lost. The app doesn't know, so it retries, and without
protection the user pays twice.

**Q: How does it work?**
The client generates a UUID per payment and sends it as `Idempotency-Key`. The server `INSERT`s it into a table
with `UNIQUE(user_id, idem_key)`, **in the same transaction as the payment**. If the key is new, the payment runs
and the response is saved on that row. If it is a duplicate, the saved response is returned with
`Idempotent-Replayed: true` and no money moves.

**Q: What if two copies arrive at exactly the same time?**
The second `INSERT` hits the unique index while the first transaction is still open, so InnoDB makes it **wait**.
When the first commits, the second gets a duplicate-key error and replays. If the first rolled back, the second runs
the payment. A test fires 20 copies at once and checks that exactly 1 transfer happened.

**Q: What if the server crashes halfway?**
The key and the payment are in one transaction, so both roll back. The key is free again and the retry runs
normally. There is no "stuck in progress" state to clean up.

**Q: Same key, different amount?**
I store a SHA-256 hash of route + body. A mismatch returns `422 IDEMPOTENCY_KEY_REUSED`.

**Q: Why save failed results too?**
If "insufficient funds" were not saved, a retry after the user adds money would *succeed*, turning an old retry
into a new payment. A real new attempt must use a new key.

**Q: How does the frontend pick keys?**
It keeps the same key when there was **no answer** (network error or 5xx), so pressing "Retry" is safe. Once the
server answered, success or business error, it makes a new key. If the user edits the amount after an
unanswered attempt, that is a new payment, so it also gets a new key.

---

## 6. Questions about the API, security and data

**Q: How does auth work?**
On register or login the server signs a JWT (`sub` = user id, expires in 2 h). Each request sends
`Authorization: Bearer <token>`; middleware verifies the signature. The wallet is always looked up from the token's
user id, never from a URL parameter, so one user cannot read another user's wallet.

**Q: What other security measures are there?**
bcrypt password hashes; the same error for "unknown email" and "wrong password" (no email discovery); a login rate
limit; parameterised SQL everywhere (no injection); Zod on every body; UUIDs as public transaction ids (not
guessable); `helmet` headers; a 10 KB JSON body limit.

**Q: Why cursor pagination instead of OFFSET?**
`OFFSET 40` still reads and throws away 40 rows, and new payments shift the pages. `WHERE wallet_id = ? AND id < ?
ORDER BY id DESC` uses the `(wallet_id, id)` index directly and stays stable. It fetches `limit + 1` rows to know
whether there is a next page.

**Q: Why MySQL rather than MongoDB?**
Money needs multi-row ACID transactions, row locks, unique indexes and CHECK constraints. A relational database
gives all of these directly.

---

## 7. Questions about testing and numbers

**Q: How is it tested?**
43 Vitest tests: 22 API tests with Supertest against a **real MySQL** database (locking can't be tested with
mocks), and 21 unit tests for money parsing and the IST day boundary. They cover auth, limits, idempotency (retry,
replayed failure, key reuse, 20 simultaneous copies), concurrency (50 parallel transfers, opposite-direction
transfers, mixed load across 5 users with a reconcile after) and the CHECK constraint.

**Q: What runs in CI?**
GitHub Actions on every push and PR: a MySQL 8.4 service container, `npm test`, the race demo and the frontend build.

**Q: Where does "~300 transfers/s" come from?**
`npm run benchmark`: 2,000 random transfers between 50 users, 50 concurrent HTTP clients, one Node process plus
MySQL on a 2-core dev container. Result: about 300/s, p95 about 240 ms, 0 errors, ledger balanced afterwards. It is a
local measurement, not a production figure.

---

## 8. Trade-offs, limits and "how would you scale it?"

**Known limits:**
- **Hot row:** every top-up locks the single SYSTEM wallet, so top-ups run one at a time.
- The login rate limiter is in memory (per instance on serverless), so production would use Redis.
- No refresh tokens. The JWT is kept in `localStorage`, which an XSS bug could read; an httpOnly cookie is the safer option.
- Idempotency keys never expire (production: delete after about 24 h with a scheduled job).
- Top-ups are simulated (a real gateway would confirm with a signed webhook).
- Single currency (INR).

**Q: How would you scale it to millions of users?**
- Split the SYSTEM wallet into several funding wallets, so top-ups don't queue on one row.
- Move history reads to read replicas; payments stay on the primary.
- Shard wallets by user id. A transfer across two shards can't use one DB transaction, so I would move to a
  saga or outbox pattern: debit, record an event, then credit asynchronously, with the ledger and idempotency
  keeping each step safe to retry.
- Put the rate limiter and idempotency fast path in Redis, and run the stateless API behind a load balancer.

**Q: What would you add next?**
Refunds as new reversing ledger entries (never edits), a real Razorpay gateway with signed webhooks, refresh tokens,
and step-up verification for large transfers.

**Q: Does it work the same on TiDB (the live demo database)?**
Yes. TiDB is MySQL-compatible. The schema sets `AUTO_ID_CACHE=1` in TiDB-only comments so ids stay in insert order
(cursor paging depends on that), and idempotency replays use `FOR UPDATE` because TiDB doesn't support `FOR SHARE`.
Tests and benchmarks run on MySQL 8.
