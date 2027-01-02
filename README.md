# System Design Lessons

Start with [why a 10 ms request can take almost a second](lessons/03-latency-vs-throughput.md). You can work through that example with just a queue of 100 requests and a single worker.

Each lesson opens with a three-step example. Follow the same idea through the diagram, then try the design question before expanding the answer. The numbers in the worked examples are for practice. Change one assumption and see whether your design still holds.

## Choose a reading path

| If you want to understand… | Read in this order |
|---|---|
| Why an app slows down at launch | [Latency](lessons/03-latency-vs-throughput.md) → [Load balancing](lessons/02-load-balancing.md) → [Scaling](lessons/04-vertical-vs-horizontal-scaling.md) → [Overload](lessons/30-backpressure-load-shedding.md) |
| Why a saved change can disappear on refresh | [Caching](lessons/01-caching.md) → [Replication](lessons/06-replication.md) → [Consistency](lessons/08-consistency-models.md) → [Multi-region systems](lessons/43-multi-region-active-active.md) |
| How checkout survives a crash | [Queues and streams](lessons/09-queues-vs-streams.md) → [Safe retries](lessons/11-idempotency.md) → [Payments](lessons/23-payment-system.md) → [Ticket booking](lessons/28-ticket-booking.md) |
| How to find a result among millions of records | [Choosing a store](lessons/05-sql-vs-nosql.md) → [Sharding](lessons/07-sharding.md) → [Storage engines](lessons/34-lsm-vs-btree.md) → [Search](lessons/44-full-text-search.md) |
| How to diagnose an outage | [Observability](lessons/14-observability.md) → [Monitoring](lessons/29-metrics-monitoring.md) → [Circuit breakers](lessons/36-circuit-breakers-bulkheads.md) → [Hot keys](lessons/37-hot-keys.md) |

## A few terms you'll see often

- **Client, server and dependency.** Your phone is a client when it asks a server for a feed. The database that server calls is one of its dependencies.
- **QPS and RPS.** Queries or requests per second measure rates. If each of 100 requests per second runs three database queries, the database sees 300 QPS.
- **p99.** Sort 100 response times from fastest to slowest. The 99th value tells you how long the second-slowest request took in that sample.
- **Replica and shard.** A replica holds another copy of the same data. A shard holds a slice of the data. Each shard can have its own replicas.
- **TTL.** Time to live tells a system when a copy or permission expires. A cached price with a 60-second TTL can become outdated well before the minute ends.
- **SLO.** A service level objective gives the team a measurable target, such as completing 99% of checkouts successfully within two seconds over a month.

A new lesson is added every day after 5 AM ET.

## Lessons

<!-- LESSONS:START -->

| # | Lesson | Sent |
|---:|---|---|
| 01 | [Caching patterns (cache-aside vs. write-through)](lessons/01-caching.md) | 2026-09-29 |
| 02 | [Load balancing](lessons/02-load-balancing.md) | 2026-09-30 |
| 03 | [Latency vs. throughput](lessons/03-latency-vs-throughput.md) | 2026-10-01 |
| 04 | [Vertical vs. horizontal scaling](lessons/04-vertical-vs-horizontal-scaling.md) | 2026-10-03 |
| 05 | [SQL vs. NoSQL, picking a data store](lessons/05-sql-vs-nosql.md) | 2026-10-04 |
| 06 | [Database replication: copies are easy, agreement is hard](lessons/06-replication.md) | 2026-10-05 |
| 07 | [Sharding, or splitting one database into many](lessons/07-sharding.md) | 2026-10-06 |
| 08 | [Consistency models, or what a read actually promises](lessons/08-consistency-models.md) | 2026-10-07 |
| 09 | [Message queues vs. event streams](lessons/09-queues-vs-streams.md) | 2026-10-08 |
| 10 | [Rate limiting](lessons/10-rate-limiting.md) | 2026-10-09 |
| 11 | [Idempotency, or how to make retries safe](lessons/11-idempotency.md) | 2026-10-10 |
| 12 | [CDNs, or moving your bytes closer to the user](lessons/12-cdns.md) | 2026-10-11 |
| 13 | [Consensus](lessons/13-consensus-raft.md) | 2026-10-12 |
| 14 | [Observability](lessons/14-observability.md) | 2026-10-13 |
| 15 | [Case study, designing a URL shortener](lessons/15-url-shortener.md) | 2026-10-14 |
| 16 | [Case study, designing a news feed](lessons/16-news-feed.md) | 2026-10-15 |
| 17 | [Case study: a chat app](lessons/17-chat-app.md) | 2026-10-16 |
| 18 | [Case study: ride-sharing](lessons/18-ride-sharing.md) | 2026-10-17 |
| 19 | [Case study: notification system](lessons/19-notification-system.md) | 2026-10-18 |
| 20 | [Case study: distributed cache](lessons/20-distributed-cache.md) | 2026-10-19 |
| 21 | [Case study: search typeahead](lessons/21-typeahead.md) | 2026-10-20 |
| 22 | [Case study: video streaming](lessons/22-video-streaming.md) | 2026-10-21 |
| 23 | [Case study: payment system](lessons/23-payment-system.md) | 2026-10-22 |
| 24 | [Case study: web crawler](lessons/24-web-crawler.md) | 2026-10-23 |
| 25 | [Case study: distributed job scheduler](lessons/25-distributed-job-scheduler.md) | 2026-10-24 |
| 26 | [Case study: collaborative editor](lessons/26-collaborative-editor.md) | 2026-10-25 |
| 27 | [Distributed transactions: two-phase commit vs sagas](lessons/27-distributed-transactions.md) | 2026-10-26 |
| 28 | [Case study: ticket booking (Ticketmaster-style)](lessons/28-ticket-booking.md) | 2026-10-27 |
| 29 | [Case study: a metrics and monitoring system](lessons/29-metrics-monitoring.md) | 2026-10-28 |
| 30 | [Backpressure and load shedding](lessons/30-backpressure-load-shedding.md) | 2026-10-29 |
| 31 | [Object storage (an S3-like blob store)](lessons/31-object-storage.md) | 2026-10-30 |
| 32 | [Distributed locks and fencing tokens](lessons/32-distributed-locks-fencing.md) | 2026-10-31 |
| 33 | [The dual-write problem: transactional outbox and change data capture](lessons/33-outbox-cdc.md) | 2026-11-01 |
| 34 | [Storage engines: LSM trees vs B-trees](lessons/34-lsm-vs-btree.md) | 2026-11-02 |
| 35 | [Time and ordering: wall clocks, Lamport clocks, HLC, and TrueTime](lessons/35-clocks-and-ordering.md) | 2026-11-05 |
| 36 | [Circuit breakers and bulkheads](lessons/36-circuit-breakers-bulkheads.md) | 2026-11-06 |
| 37 | [Hot keys and hotspot mitigation](lessons/37-hot-keys.md) | 2026-11-07 |
| 38 | [Case study: file sync (Dropbox-style)](lessons/38-file-sync.md) | 2026-11-14 |
| 39 | [Case study: ad click aggregation (streaming counts you can bill on)](lessons/39-ad-click-aggregation.md) | 2026-11-21 |
| 40 | [Case study: a real-time leaderboard (top-K and "what's my rank?")](lessons/40-leaderboard.md) | 2026-11-28 |
| 41 | [Probabilistic data structures: Bloom filters, HyperLogLog, Count-Min Sketch](lessons/41-probabilistic-data-structures.md) | 2026-12-05 |
| 42 | [Case study: stock exchange matching engine](lessons/42-matching-engine.md) | 2026-12-12 |
| 43 | [Multi-region active-active architecture](lessons/43-multi-region-active-active.md) | 2026-12-19 |
| 44 | [Full-text search engine (inverted index & scatter-gather)](lessons/44-full-text-search.md) | 2026-12-26 |
| 45 | [Zero-downtime schema migrations (expand/contract)](lessons/45-zero-downtime-schema-migrations.md) | 2027-01-02 |

_45 lessons so far._

<!-- LESSONS:END -->

## Updating the index

After adding a new `lessons/NN-slug.md` file, regenerate the table above:

```sh
python3 scripts/build-index.py
```
