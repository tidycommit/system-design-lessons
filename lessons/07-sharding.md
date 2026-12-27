# 07. Sharding, or splitting one database into many

_Sent 2026-10-06_

## Why can evenly sized shards be overloaded?

1. Split 100 shops across four databases, 25 shops each. One shop sends 600 writes per second. Each other shop sends four.
2. The busy database handles 600 + 24 × 4 = 696 writes per second. Each other one handles 100.
3. Moving the big shop alone buys isolation. If one machine tops out at 500 writes per second, that shop still needs to split its own traffic.

## How it works

Yesterday's lesson on replication copied the same data onto several machines. That helps with reads and failover, but every copy still holds *all* the data, and the leader still takes *every* write. Once your data or write volume outgrows the biggest machine you can buy, you need **sharding**: splitting the data so each node owns only a slice of it.

A **shard key** decides where each row goes. A good key spreads load evenly and keeps most queries on a single shard. A bad key gives you a distributed system that's slower than the one machine you started with.

```mermaid
flowchart LR
    App[App or query router] -->|"hash(user_id) mod 1024"| Map[Logical shard map]
    Map --> L1["Logical shards 0-255"]
    Map --> L2["Logical shards 256-511"]
    Map --> L3["Logical shards 512-767"]
    Map --> L4["Logical shards 768-1023"]
    L1 --> P1[(DB node A)]
    L2 --> P2[(DB node B)]
    L3 --> P3[(DB node C)]
    L4 --> P4[(DB node D)]
```

**Three ways to route rows to shards**
- **Hash sharding** hashes the key and maps the result to a shard. Load spreads evenly, but a range query like "orders from last week" has to hit every shard.
- **Range sharding** gives each shard a continuous span of keys, like A to F or a block of dates. Range queries are great, but keys that keep increasing, like timestamps or auto-increment IDs, pile every new write onto the last shard.
- **Directory sharding** keeps a lookup table that maps each key to its shard. It's the most flexible, since you can move any tenant anywhere, but that lookup table becomes something you have to keep fast and always available.

The trick that saves you later is **logical shards**. Split the data into far more shards than you have machines, say 1,024 shards on 4 nodes. When you need more capacity, you move whole logical shards to new machines and never rehash individual rows. Because the mapping from key to logical shard never changes, a resize is just "move these shards from node A to node E," a bounded operation instead of a full reshuffle.

**In the real world:** Instagram's 2012 engineering blog post describes how they sharded PostgreSQL. They created thousands of logical shards, each one a Postgres schema, and spread them across a much smaller number of physical servers. As they grew, they moved logical shards to new hardware without re-splitting any data. They also built the shard ID into every 64-bit object ID: 41 bits of timestamp, 13 bits of shard ID, and 10 bits of sequence number. Any ID tells you which shard it lives on without a lookup, and IDs still sort roughly by time.

**A second example: Notion's "Herding elephants" (2021).** Notion sharded Postgres by **workspace ID**. Each workspace was assigned to one of 480 logical shards, and the 480 logical shards were spread evenly across 32 physical databases (15 logical shards per database). Application code maps a workspace ID to a logical shard, then a fixed table maps the logical shard to a physical database, so moving to new hardware only changes that second mapping. The choice of key mattered as much as the count: because almost every query in Notion is scoped to a workspace, sharding by workspace keeps nearly all queries on a single shard and avoids cross-shard fan-out. They picked 480 because it factors cleanly into many possible physical-database counts (4, 8, 16, 32, ...), leaving room to grow.

**Tradeoffs and gotchas**
- **Hot spots.** Even a perfect hash can't split a single key. If you shard by `user_id`, a celebrity with 100 million followers still lives on one shard. You can split that key further, handle the heaviest users specially, or put a cache in front of them (lesson 37).
- **Cross-shard queries.** Any query without the shard key has to fan out to every shard and gather the results. Your p99 is then set by the slowest shard, which is the tail-latency problem from (lesson 3) coming back.
- **Cross-shard transactions.** Joins and ACID guarantees mostly stop at the shard boundary. Either design so related data shares a shard key (all of a customer's orders live with that customer), or take on two-phase commit or sagas (lesson 27).
- **Rebalancing.** With plain `hash mod N`, changing N moves almost every key. Consistent hashing (from lesson 2) or logical shards keep that movement small, but migrating data while the system is live is still one of the riskiest things a team does. Do it with dual writes and a verification pass before cutting reads over.
- **Secondary indexes fragment.** An index on a non-shard-key column either lives per shard (and every lookup fans out) or needs a separate global index you maintain yourself.
- **Sharding too early** means paying the complexity cost for nothing. Try scaling up (lesson 4), read replicas, caching, and archiving old data first.

**When to use, when not.** Shard when a single primary can no longer hold the write volume or the dataset, and only after you've exhausted vertical scaling, read replicas, and caching. Choose the key by looking at your dominant query: pick the column that scopes almost all of your reads and writes (user, workspace, tenant). Avoid sharding when cross-entity queries are your bread and butter, because every one of them becomes a scatter-gather.

## Try this

You're building a multi-tenant SaaS app. Most tenants are small, but three enterprise customers each generate 30% of all writes. Do you shard by `tenant_id`, by `user_id`, or by something else? How do you keep those three from overwhelming their shards, and what happens to your "usage across all tenants this month" admin report?

<details>
<summary>Compare your answer with one possible design</summary>

Keep small tenants together by tenant ID. Give each large tenant several partitions selected by a stable hash of a busy entity such as project ID. With uniform traffic, six partitions turn a 30% tenant into six 5% shares. Verify that one project doesn't dominate.

Keep a directory of tenant placements so large accounts can move independently. Queries for an entire large tenant must combine results. Stream usage records into a reporting store so the monthly report doesn't compete with live writes on every shard.

</details>

**Related lesson** · [37. Hot keys and hotspot mitigation](37-hot-keys.md) · [All lessons](../README.md#lessons)
