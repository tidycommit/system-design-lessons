# 44. Full-text search engine (inverted index & scatter-gather)

_Sent 2026-12-26_

## How does search find two words together?

1. Issue 1 says “retry after timeout”, issue 2 says “retry now” and issue 3 says “timeout retry”. Build a list for each word. Retry appears in [1, 2, 3] and timeout in [1, 3].
2. For `timeout AND retry`, keep IDs in both lists. Issues 1 and 3 survive. No need to scan the original text of issue 2.
3. For the phrase “timeout retry”, check word positions too. Only issue 3 has the two words next to each other in that order. Ranking decides which matching issues appear first.

## How it works

A normal index on an issue title can help find titles beginning with a word. What if the word could appear anywhere in the description? Scanning every description for each query gets expensive. A full-text index lets the database or search service start with the documents containing the requested words and rank those matches.

**The shape.**

```mermaid
flowchart LR
  C[Client query] --> CO[Coordinator node]
  CO -->|1. Scatter query| S1[Shard 1<br/>immutable segments]
  CO -->|1. Scatter query| S2[Shard 2<br/>immutable segments]
  CO -->|1. Scatter query| S3[Shard 3<br/>immutable segments]
  S1 -->|top-K doc_ids + scores| CO
  S2 -->|top-K doc_ids + scores| CO
  S3 -->|top-K doc_ids + scores| CO
  CO -.->|2. Fetch winners only| S1
  CO -.->|2. Fetch winners only| S3
```

Three pieces make modern full-text search work at scale:

- **Inverted index.** Instead of mapping `doc_id -> words`, an analysis pipeline (tokenizer, lowercaser, stemmer) maps each normalized term to a sorted **posting list** of `doc_id`s—plus term frequency and token positions for phrase queries (`"rate limit"`). Evaluating `timeout AND retry` becomes a fast sorted-list intersection using skip pointers or compressed bitsets (Roaring bitmaps).
- **Immutable segments (near-real-time writes).** Like an LSM tree (lesson 34), incoming writes append to a durability log (translog) and an in-memory buffer, then periodically publish small, immutable index segments. Readers can keep using existing segments, and background merges compact segments while dropping tombstones for deleted or updated docs.
- **Two-phase scatter-gather (Query-then-Fetch).** Documents are hash-partitioned across shards. Because a query can match documents on any shard, a coordinator splits execution into two hops:
  1. **Query phase:** Scatter the query to every target shard. Each shard scores its local matches (typically **BM25**) and returns only its top *K* `(doc_id, score)` pairs—not full documents.
  2. **Fetch phase:** The coordinator merges the shard lists into the global top *K*, then fetches full document payloads only for those *K* winners.

**Real-world example.** **Elasticsearch / OpenSearch** (built on Apache Lucene) is the canonical implementation: every shard is a standalone Lucene index of immutable segments refreshed every 1 second by default, giving **near-real-time (NRT)** visibility without sacrificing write throughput. At multi-tenant SaaS scale—such as **Slack** or **Shopify**—scattering every query across all shards wastes CPU and inflates tail latency, so they attach a **routing key** (`workspace_id` or `shop_id`) to keep each tenant's documents on a single shard (or small shard subset). Normal queries hit one shard instead of fanning out to fifty, while oversized enterprise tenants get dedicated indices or shards so they don't become noisy neighbors (lesson 37).

**Tradeoffs and failure modes.**
- **Scatter-gather tail-latency amplification.** Fanning out to 50 shards means waiting on the slowest one: if shard delays are independent and each shard is slow 1% of the time, `1 - 0.99^50 ≈ 39%` of queries hit the tail. Shrink fan-out with routing keys, or hedge slow shard requests against replicas.
- **Deep pagination explosion.** Asking for `from=10000, size=10` forces *every* shard to rank and ship its top 10,010 `(doc_id, score)` pairs to the coordinator—sorting `N × 10,010` entries in memory just to keep 10. Use cursor-based pagination (`search_after` on `(score, doc_id)`) instead of deep offsets.
- **Cross-shard IDF skew.** BM25 weights rare words higher using inverse document frequency (IDF), computed locally per shard by default. If shards are small or unevenly routed, identical documents score differently depending on which shard holds them. Distributed IDF fixes ranking accuracy at the cost of an extra network round-trip.
- **Update churn and merge storms.** Inverted indexes don't update in place—every update writes a delete tombstone plus a brand-new document. Indexing high-churn fields (live view counts, inventory numbers) triggers constant segment flushes and heavy background merges that starve queries of disk I/O. Keep volatile fields in a primary store or batch-sync them via CDC (lesson 33).
- **NRT visibility lag.** A document isn't searchable until the next segment refresh. Forcing a synchronous refresh on every write creates tiny segments and collapses throughput; instead, serve "read your own write" views from the primary DB by ID and reserve search for discovery.

## Try this

You're designing search for a B2B SaaS issue tracker with 100,000 workspaces: 99% have under 50,000 issues, while the top 100 enterprise workspaces have 10M+ issues each. Users expect sub-150 ms full-text search with filters (`status`, `assignee`, `label`), and when someone files a new issue they immediately land on the workspace's issue list expecting to see it. How do you shard and route the search index, how do you handle the 100 giant workspaces without degrading everyone else, and how do you keep NRT refresh lag from breaking the "just filed an issue" experience?

<details>
<summary>Compare your answer with one possible design</summary>

Route ordinary workspaces by workspace ID into shared shards. Keep a directory mapping huge workspaces to dedicated shard groups split by issue ID. Always enforce workspace access and apply status, assignee and label filters before ranking. Merge only the best candidates and fetch just the displayed page.

Return the created issue from the primary store. Temporarily merge it into the creator's matching list by issue ID until search catches up, respecting filters and permissions. Test the 150 ms target separately for small and giant tenants, tracking slowest-shard time and delay until new issues appear.

</details>

**Related lesson** · [21. Search typeahead](21-typeahead.md) · [All lessons](../README.md#lessons)
