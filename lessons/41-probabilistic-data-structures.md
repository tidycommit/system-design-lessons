# 41. Probabilistic data structures: Bloom filters, HyperLogLog, Count-Min Sketch

_Sent 2026-12-05_

## Why trust a negative answer more than a positive one?

1. Imagine eight switches, all off. Adding URL A turns on switches 1 and 4. Adding B turns on 4 and 6.
2. URL C maps to 1 and 6. Both are on even though C was never added. This is a false positive caused by overlap.
3. URL D needs 2 and 4. Switch 2 is off, so D is definitely absent from this correctly maintained filter. Clearing 4 to remove A would break that guarantee for B.

## How it works

**The problem.** Some questions are expensive to answer exactly and cheap to answer *almost*: "Have we seen this URL before?" across 10B crawled pages, "How many unique visitors did this post get?" across billions of events, "Which IPs are the top talkers right now?" on a 10 Gbps stream. Exact answers need memory proportional to the data (a hash set of every ID). Probabilistic structures trade a small, *bounded* error for memory that's fixed or tiny. The skill is knowing which direction each one is allowed to be wrong.

**The three you'll actually use.**

```mermaid
flowchart LR
  Q1["Is X in the set?"] --> BF["Bloom filter<br/>false positives only<br/>~10 bits/item for 1%"]
  Q2["How many distinct X?"] --> HLL["HyperLogLog<br/>~0.8% std error<br/>12 KB in Redis, any N"]
  Q3["How often did X occur?<br/>Top-K?"] --> CMS["Count-Min Sketch<br/>overestimates only<br/>error ~ total / width"]
```

- **Bloom filter (membership).** A bit array of m bits and k hash functions. Insert sets k bits; lookup checks them. If any bit is 0, the item is *definitely not* there. If all are 1, it's *probably* there. False-positive rate ≈ (1 − e^(−kn/m))^k, minimized at k = (m/n)·ln 2, which works out to about 9.6 bits per item for 1% and ~14.4 for 0.1%. No false negatives, and no deletes (a counting Bloom filter or a cuckoo filter adds them).
- **HyperLogLog (cardinality).** Hash each item, use the first bits to pick one of m registers, and store the longest run of leading zeros seen in the rest. Long zero runs are rare, so they reveal how many distinct items went by. Standard error ≈ 1.04/√m. Redis uses m = 16,384 registers in 12 KB for 0.81%, whether you add 1,000 or 1 billion IDs. Two HLLs merge by taking the max per register, so daily sketches roll up into weekly ones for free.
- **Count-Min Sketch (frequency).** d rows of w counters, one hash per row. Increment one counter per row; estimate = the *minimum* across rows. Collisions only add, so it never undercounts. With w = ⌈e/ε⌉ and d = ⌈ln(1/δ)⌉, the overcount is at most ε × (total events) with probability 1 − δ. Pair it with a small heap to track top-K heavy hitters.

**Real-world example.** LSM storage engines (lesson 34) are the classic Bloom filter user: Bigtable, Cassandra, and RocksDB keep one per SSTable so a point read skips files that can't hold the key instead of touching disk for each. Reddit's 2017 "View Counting at Reddit" post describes counting unique post views with HyperLogLog in Redis, because a per-post set of viewer IDs would have used far too much memory for very popular posts. BigQuery's `APPROX_COUNT_DISTINCT` runs HyperLogLog++ (Heule, Nunkesser, Hall, 2013), and Count-Min comes from Cormode and Muthukrishnan (2005), widely used for heavy-hitter detection in network monitoring.

**Tradeoffs and failure modes.**
- **Know which way it lies.** A Bloom "yes" needs a real check behind it (fine for "skip the disk read", wrong for "this username is taken, reject it" unless you confirm). Count-Min overcounts rare items the most, relative to their true value, so don't bill on it.
- **Sizing is fixed upfront.** A Bloom filter sized for 10M items that gets 50M has a terrible false-positive rate, and it fails silently. Track the fill count and rebuild, or use scalable/layered filters.
- **Hash quality matters.** Weak or correlated hashes break the math. Use a good 64-bit hash (xxHash, Murmur3) and the double-hashing trick (h1 + i·h2) instead of k unrelated functions.
- **Small N.** Below a few thousand items, an exact set is small and simpler. Redis HLL even starts in a sparse, near-exact encoding for that reason.
- **Adversarial input.** If attackers can pick keys, they can aim for collisions and saturate a filter or inflate counts. Use a keyed hash (e.g. SipHash with a secret seed).
- **Explaining the number.** "Unique viewers: 1,204,331" looks exact. Round it in the UI, or label it approximate, before someone reconciles it against a SQL count and files a bug.

**When to use what.** Bloom for "probably seen / definitely not" in front of something expensive (disk, network, a database). HLL for distinct counts you need to merge across time or shards. Count-Min plus a heap for top-K and frequency on streams. If the answer feeds money, security decisions, or anything a user will dispute, keep the exact path and use the sketch only as a fast pre-filter.

## Try this

A web crawler (lesson 24) must avoid refetching URLs: 5B URLs seen so far, growing 200M/day, across 50 crawler workers. Size a Bloom filter for a 0.1% false-positive rate. Where does it live (one shared service, or sharded by URL hash per worker)? What does a false positive cost you here versus a false negative, and how do you handle growth without a full rebuild, plus URLs you *want* to recrawl weekly?

<details>
<summary>Compare your answer with one possible design</summary>

For five billion entries and error probability 0.001, use about −ln(0.001) / ln(2)² ≈ 14.38 bits per entry. That's 71.9 billion bits, about 9 GB total or 180 MB per worker across 50 even shards, with about ten bit probes per URL.

Route by stable URL hash. Check positives against an exact URL schedule so a false positive can't hide a new page. A missing entry after data loss could cause a repeat fetch. Add filter layers with error budgets summing to 0.1% as traffic grows. Use next-due timestamps for weekly revisits.

</details>

**Related lesson** · [24. Web crawler](24-web-crawler.md) · [All lessons](../README.md#lessons)
