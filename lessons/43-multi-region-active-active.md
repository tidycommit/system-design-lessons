# 43. Multi-region active-active architecture

_Sent 2026-12-19_

## What can two regions decide independently?

1. Two teams request the same workspace name while the link between regions is down. Both local registries show the name as free.
2. If both regions approve it, two teams now own the same URL. Picking a winner later breaks a promise already made.
3. Route claims through one authority that can commit with a majority. A region unable to reach that majority must wait or reject the claim. Existing teams may still work locally.

## How it works

**The problem.** Running your system in a single region leaves distant users paying 150–300 ms of speed-of-light round-trip latency and turns a regional outage into total downtime. Active-passive (a warm standby region) helps with disaster recovery, not latency—and standby regions that don't serve live traffic tend to rot until the day you need them. **Active-active** serves live reads and writes from multiple regions at once, which immediately forces you to confront physics, data ownership, and conflicting writes.

**The shape.**

```mermaid
flowchart TB
  U[Global users] --> DNS[GeoDNS / Anycast<br/>health-checked routing]
  DNS --> RA[Region A — US-East<br/>stateless API + local cache]
  DNS --> RB[Region B — EU-West<br/>stateless API + local cache]
  RA --> DBA[(Region A store)]
  RB --> DBB[(Region B store)]
  DBA <-->|async replication /<br/>cross-region consensus| DBB
  RA -.->|home-region write proxy<br/>when pinned| RB
```

The stateless tier is the easy part: run identical API fleets in each region behind GeoDNS or Anycast routing. The real design choice is how you handle **state**—and mature systems almost never use one strategy for all data:

- **Home-region (cell/pod) pinning.** Each tenant or user is assigned a home region that owns their writes. Local reads are fast; if a user travels or hits another region, writes proxy to their home region. You get zero write conflicts and regional blast-radius isolation, at the cost of failover taking seconds to minutes to promote a replica and re-home traffic.
- **Multi-leader async replication.** Every region accepts writes locally and replicates asynchronously to peers. Lowest write latency and survives WAN partitions, but concurrent writes to the same key collide. You must pick a conflict-resolution rule: last-write-wins (which silently drops updates—lesson 35), CRDTs, or domain-specific merges (e.g., union of sets, append-only logs).
- **Globally coordinated consensus.** Span Raft or Paxos groups across regions (Spanner/CockroachDB style) so every write is strongly consistent everywhere. No conflicts and clean invariants, but every write pays cross-region RTT (typically 50–150 ms) and a region loss still needs a surviving quorum.

**Real-world example.** Netflix built an active-active architecture across multiple AWS regions (documented in its 2013 "Active-Active for Multi-Regional Resiliency" write-up) and exercises it routinely with Chaos Kong regional evacuation drills. Stateless services run in every region behind Route 53 and Zuul, while high-volume playback state lives in Cassandra with `LOCAL_QUORUM` reads/writes and asynchronous cross-region replication—trading brief staleness for single-digit-millisecond local latency. Critically, Netflix does not force everything into async multi-leader: billing and account sign-up keep stricter consistency boundaries. By contrast, Shopify uses a pod/cell model that pins each merchant to a home region so checkout doesn't fight cross-region inventory conflicts, while keeping the machinery to evacuate pods to another region during an outage.

**Tradeoffs and failure modes.**
- **Invariants break under async multi-leader.** CRDTs and LWW can merge two edits to a profile, but they cannot enforce global invariants like "gift card balance ≥ 0" or "username is globally unique." Two partitioned regions will happily spend the same balance twice.
- **Cold caches and capacity cliffs on failover.** Evacuating Region A into Region B can instantly double B's traffic while B's caches are cold for A's users. Without pre-provisioned headroom (often running regions at ≤50% peak utilization) and load shedding (lesson 30), failover turns a single-region outage into a global collapse.
- **Hidden single-region dependencies.** Active-active fails silently when a "minor" shared service—auth, feature flags, a config database, or a control plane—still lives in one region. The only reliable way to find these is scheduled regional evacuation drills, not architecture diagrams.
- **Data residency and egress cost.** Regulations like GDPR may prohibit replicating EU personal data to US regions, forcing home-region pinning regardless of latency. Meanwhile, cross-region replication traffic and 2x headroom make active-active noticeably more expensive than single-region deployments.
- **Read-your-writes across regions.** If a client's DNS or Anycast route flaps between regions mid-session, async replication lag causes users to miss their own writes. Stick sessions to a region unless that region is actually unhealthy.

## Try this

You run a SaaS project-management app with 50,000 teams across North America and Europe. Teams want low latency, and enterprise customers want under-5-minute regional failover. You have three kinds of data: (1) user sessions, (2) team boards and tasks, and (3) a globally unique workspace-slug registry (`app.example.com/<slug>`). Which multi-region strategy do you choose for each, and what is the first thing likely to fail when US-East goes dark at 11 AM ET?

<details>
<summary>Compare your answer with one possible design</summary>

Use local session validation with bounded lifetimes and a defined revocation delay. Give each team one home writer for boards and tasks, with nearby read replicas. Use a strongly consistent conditional insert for global slugs with voters in independent failure domains.

Expect a rush of reconnects, cold caches and database connections in the surviving region. Reserve capacity and rehearse detection, fencing, promotion and traffic changes inside five minutes. Check replica lag before promotion. Asynchronous copying can lose recent edits, so decide which teams require remote acknowledgment.

</details>

**Related lesson** · [06. Database replication: copies are easy, agreement is hard](06-replication.md) · [All lessons](../README.md#lessons)
