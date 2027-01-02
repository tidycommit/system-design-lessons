# 45. Zero-downtime schema migrations (expand/contract)
_Sent 2027-01-02_

**The problem.** During a rolling deploy, old and new versions of your code run against the same database at the same time, sometimes for hours if you canary. So any schema change has to work with both version N and version N+1. On top of that, a "simple" `ALTER TABLE` on a hot table can take a lock or rewrite the whole table, which turns a 2-second change into an outage. Zero-downtime migration is the discipline of breaking one breaking change into several compatible steps, each safe to deploy and safe to roll back.

**The shape.**

```mermaid
flowchart LR
  E[1. Expand<br/>add new column/table<br/>nullable, no readers] --> W[2. Dual-write<br/>code writes old + new]
  W --> B[3. Backfill<br/>copy history in<br/>small batches]
  B --> R[4. Switch reads<br/>behind a flag,<br/>verify parity]
  R --> S[5. Stop old writes]
  S --> C[6. Contract<br/>drop old column<br/>after a soak period]
```

Take a rename, `users.name` to `users.full_name`. Done in one step, whichever deploy goes out first breaks the other version. Done as expand/contract:

- **Expand.** Add `full_name` as nullable. Nothing reads it yet, so old code doesn't care.
- **Dual-write.** Ship code that writes both columns on every insert and update. (A trigger works too, but hides logic in the database.)
- **Backfill.** Copy `name` into `full_name` for existing rows in batches of a few thousand by primary key range, with a pause between batches. That keeps transactions short, replicas caught up, and locks brief.
- **Switch reads.** Move reads to `full_name` behind a feature flag. Run a parity check (compare a sample, or shadow-read both and log mismatches) before you trust it.
- **Stop old writes, then contract.** Stop writing `name`, wait until no running code or report touches it, then drop it. Every step before this one can be undone by redeploying the previous version. The drop can't, so it goes last and waits.

**Database-level traps (Postgres flavor, same ideas in MySQL).**
- **The lock queue.** `ALTER TABLE` needs an `ACCESS EXCLUSIVE` lock. If a long-running query holds the table, the ALTER waits, and every new query queues behind the ALTER. A metadata-only change can still freeze the table. Always `SET lock_timeout = '2s'` and retry, rather than waiting forever.
- **Rewrites vs metadata-only.** Since Postgres 11, `ADD COLUMN ... DEFAULT <constant>` no longer rewrites the table. Changing a column's type usually still does.
- **Indexes.** Use `CREATE INDEX CONCURRENTLY`. It doesn't block writes, but it can't run inside a transaction, and a failed run leaves an `INVALID` index that you have to drop and rebuild.
- **NOT NULL on a big table.** Add `CHECK (col IS NOT NULL) NOT VALID` (instant), then `VALIDATE CONSTRAINT` (scans without blocking writes). On Postgres 12+, `SET NOT NULL` can then use the valid constraint and skip its own full scan.

**Real-world example.** **Stripe** described this pattern in *Online migrations at scale* (2017) as four steps: dual-write to the old and new stores, move all reads to the new one, move all writes to the new one, then remove the old data. They used it to move hundreds of millions of subscription records while the API stayed up. On the MySQL side, **GitHub** open-sourced **gh-ost** (2016) for online table changes. It builds a "ghost" copy of the table with the new schema, copies rows in chunks, applies ongoing changes by reading the **binlog** instead of using triggers, then swaps the tables with an atomic rename. The older **pt-online-schema-change** does the same job with triggers, which adds write load on the hot table. That extra load is a big part of why GitHub built gh-ost. gh-ost can also throttle itself on replica lag and pause on demand.

**Tradeoffs and failure modes.**
- **It's slow on purpose.** One rename becomes 4–6 deploys over days or weeks. That's the price of being able to roll back at every step except the last.
- **Dual-write drift.** App-level dual writes can diverge: one write succeeds, the other fails, or a code path someone forgot writes only the old column. Backfill after dual-writing starts (not before), make the backfill idempotent, and keep the parity check running until the switch.
- **Backfill vs production load.** An unthrottled backfill causes replica lag, which then causes stale reads and failover risk (lesson 6). Throttle on replica lag and p99, not just a fixed sleep.
- **Forgotten readers.** BI jobs, CDC consumers (lesson 33), search indexers, and old mobile clients still on an older API version can depend on the old column long after your service stops. Contract only after you check query logs and the consumer list.
- **ORM surprises.** Some ORMs cache the column list or run `SELECT *` into strict structs, so dropping a column crashes old pods even though they "don't use it". Tell the ORM to ignore the column one deploy before you drop it.

**Try this.** You run a 2-billion-row `orders` table in MySQL with 24/7 traffic, and `shipping_address` is a free-text column. Product wants structured addresses in a new `addresses` table (one-to-many with customers, reused across orders). Three services and a nightly finance export read `orders.shipping_address`, and mobile clients on old versions hit an API that returns it for up to 90 days. Lay out the migration steps, say where each one can roll back, how you'd backfill without hurting replica lag, how you'd prove the new data matches the old, and when you're allowed to drop the column.
