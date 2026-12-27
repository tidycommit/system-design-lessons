# 28. Case study: ticket booking (Ticketmaster-style)

_Sent 2026-10-27_

## How do two people avoid buying the last seat?

1. A seat starts available. Two buyers load the map before either clicks. Both see green.
2. Each submits a request to change the seat from available to held. The database checks the condition while applying the change.
3. One request changes a row. The other changes zero rows and asks the buyer to choose again. The map can be slightly stale because the final decision happens at the write.

## How it works

**The problem.** A stadium has 60,000 seats and 2 million fans arrive in the same minute. Every seat has to be sold exactly once, nobody should pay for a seat someone else got, and the site can't fall over. This one is hard because of contention, not storage: thousands of people want the same few rows at the same moment.

**Core design: separate the hold from the sale.**

1. **Waiting room.** Before anyone touches inventory, put them in a virtual queue at the edge (CDN or a lightweight queue service). Admit users at a rate the booking backend can handle, and hand each one a signed, short-lived token. This turns an unbounded spike into a steady flow you control.
2. **Seat hold with a TTL.** When a user picks a seat, grab it with one atomic conditional write:
   `UPDATE seats SET state='HELD', hold_id=:h, expires_at=now()+interval '10 min' WHERE event_id=:e AND seat_id=:s AND (state='AVAILABLE' OR (state='HELD' AND expires_at < now()))`
   One row updated means you got it; zero means someone beat you. Redis `SET seat:{e}:{s} {hold} NX PX 600000` does the same job when it sits in front of the database. Either way the TTL means an abandoned cart frees the seat with no cleanup job.
3. **Checkout.** Charge using an idempotency key tied to the hold_id (lesson 23). Then flip `HELD` to `SOLD` with another conditional write that requires `hold_id = :h`. If payment succeeds but the hold expired, refund automatically; that's rare but it will happen.
4. **Reads stay cheap.** The seat map users browse is a cached, slightly stale view. Only the hold step has to be strongly consistent, and it's scoped to a single seat row, so you get row-level contention instead of a global lock.

```mermaid
flowchart LR
  U[Fans] --> WR[Waiting room / queue at edge]
  WR -->|admit N per sec + token| API[Booking API]
  API --> MAP[(Cached seat map, stale OK)]
  API -->|conditional write, TTL| INV[(Seat inventory, sharded by event)]
  API --> PAY[Payment, idempotency key = hold_id]
  PAY -->|HELD to SOLD if hold_id matches| INV
  INV -. expired holds become available .-> MAP
```

**Real-world example.** On Nov 15, 2022, the Taylor Swift Eras Tour presale on Ticketmaster broke down. Ticketmaster said the system saw about 3.5 billion requests, four times its previous peak, and it ended up pausing and then cancelling the general public sale. The lesson people took away: the waiting room and bot filtering are core parts of the system, not extras. Ticketmaster's Verified Fan presale codes exist to shrink and screen the crowd before it ever reaches inventory.

**A second example: Cloudflare Waiting Room (2021).** Cloudflare's "Building Waiting Room on Workers and Durable Objects" shows the admission-control half built as a product. It enforces two limits: how many users can be active at once, and the **new users admitted per minute** (a rate, not a count). When capacity is full, a visitor gets an encrypted cookie holding a minute-based bucket ID and their check-in and acceptance times, and the page refreshes until a slot opens. The counting is itself a distributed-systems problem: edge Workers report queue and admission counts to per-data-center Durable Objects, which roll up into a single global Durable Object so the whole network shares one approximate view of how full the room is. It's a concrete model for the "admit at a controlled rate" box in the diagram, and it shows that even the waiting room needs a consistent global counter (lesson 37) to avoid over-admitting.

**Tradeoffs and failure modes.**
- **Hold length.** Long holds feel kind to buyers, but bots use them to hoard seats and inventory looks sold out when it isn't. Short holds push real buyers out halfway through checkout. Cap holds per token and per account.
- **Hot events.** Shard inventory by event, which means one huge on-sale lands on one shard. Spread it by section within the event, and rely on the queue's admit rate as your real throttle (lesson 37).
- **General admission vs reserved seating.** GA is just a counter, so use an atomic decrement or pre-split the count into buckets so writers don't all fight over one row. Reserved seating needs a lock per seat.
- **"Best available" picking.** If the server picks seats for you, contention moves into the allocator. Hand out candidate blocks per worker instead of letting every request scan the whole map.
- **Global admission counting.** Admitting "N per minute" across many edge locations needs a shared counter, or every location admits N and you overshoot. Cloudflare solved this with aggregated Durable Objects; the general version is a split or approximate counter.
- **Fairness vs throughput.** A strict first-in-first-out queue is fair but rewards whoever hammers the refresh button. Randomizing everyone who joins before the start time is fairer, which is why many queues shuffle early arrivals.
- **Stale map.** Users click seats that are already gone. That's fine as long as the hold step is the source of truth and the UI handles losing the race gracefully.

**When to use what.** Always put a waiting room in front of a high-demand on-sale; admission control, not clever inventory code, is what keeps the backend alive. Use per-seat conditional writes (or Redis `SET NX PX`) for reserved seating, and a split or approximate counter for general admission. Make the browsable seat map a cached, stale view and keep strong consistency only on the hold and sale steps. Reserve bot screening and verified-fan gating for events where demand dwarfs supply, because they shrink the crowd before it reaches you.

## Try this

A festival sells 100,000 general admission tickets in three price tiers, with a limit of 4 per person, and the cheapest tier always sells out in seconds. Design the inventory counter so it doesn't become one hot row, enforce the per-person limit across retries and multiple devices, and decide what happens to a held ticket when the buyer's card declines on the third try.

<details>
<summary>Compare your answer with one possible design</summary>

Divide each tier's real inventory among several counters whose allocations sum to that tier's supply. Reserve from a bucket only when it has enough left. Try another bucket or rebalance small leftovers. Never give each bucket the whole tier's allowance.

In one transaction, record the unique request, reserve inventory and check that held plus sold tickets across tiers stay at four or less for the verified buyer. On a third confirmed decline, transition the hold to released once and return its quantity and quota. Resolve uncertain payment results first.

</details>

**Related lesson** · [37. Hot keys and hotspot mitigation](37-hot-keys.md) · [All lessons](../README.md#lessons)
