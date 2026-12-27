# 39. Case study: ad click aggregation (streaming counts you can bill on)

_Sent 2026-11-21_

## Why can a correct daily total arrive too late?

1. An ad costs $1 per click. At noon, the dashboard shows $4,900 spent against a $5,000 cap.
2. Clicks arrive at ten per second. The remaining $100 lasts ten seconds. A dashboard updated once per minute could miss the crossing by 50 seconds.
3. If serving continues for those 50 seconds, that's another $500 before accounting for late clicks. A billing report can be accurate and still be too slow to control serving.

## How it works

**The problem.** Advertisers pay per click, so you need per-ad click counts per minute: near real time for dashboards and budget pacing ("stop serving this campaign, it hit its daily cap"), and exact enough to invoice. Say 10B clicks/day, about 115k/s on average and several times that at peak. The naive design, `UPDATE ads SET clicks = clicks + 1` per click, melts on hot ads (lesson 37), double-counts on retries, and can't answer "how many clicks did ad 42 get between 10:03 and 10:04" after the fact. The real problem is three things at once: high-volume ingest, correct time windows, and counting each click exactly once.

**The shape.**

```mermaid
flowchart LR
  C[Click redirect service] -->|click_id, ad_id, event_time| K[(Kafka: raw clicks, partitioned by ad_id)]
  K --> S[Stream aggregator: dedupe + 1-min tumbling windows by event time]
  S -->|per-window counts, transactional| K2[(Kafka: aggregates)]
  K2 --> O[(OLAP store: ad_id, minute, count)]
  O --> D[Dashboards / pacing / billing queries]
  K --> R[(Raw log in object storage)]
  R -->|nightly batch recount| O
```

- **Ingest:** the click redirect service assigns a unique `click_id` and records `event_time` at the edge, then appends to a log partitioned by `ad_id`. Writing the raw event first means you can always recompute.
- **Aggregate:** a stream job (Flink, Kafka Streams, Dataflow) keeps per-`(ad_id, minute)` counters in local state and emits a row when the window closes. Pre-aggregating turns 115k writes/s into one row per active ad per minute.
- **Serve:** an OLAP store (Druid, Pinot, ClickHouse) holds the minute rows and rolls them up to hours and days for queries.

**Event time vs processing time.** A phone on a train sends its click 4 minutes late. If you bucket by when the event *arrived*, that click lands in the wrong minute and your billing windows depend on network luck. Bucket by when it *happened*, and you need a rule for when a window is "done". That rule is the **watermark**: the stream's estimate that "no more events older than T are coming." The window for 10:03 fires when the watermark passes 10:04. Events that show up after that are **late**: you either allow a lateness period and emit a corrected count (an update, not a new row), or drop them to a side output for the batch job to pick up. Google's Dataflow model paper (Akidau et al., VLDB 2015) is the clearest write-up of watermarks, triggers, and allowed lateness, and it's what Apache Beam implements.

**Exactly once, honestly.** Every hop retries, so the default is at-least-once. Two pieces make the *result* exactly-once:
1. **Dedupe on `click_id`** (lesson 11). Keep seen IDs in keyed state with a TTL a bit longer than your lateness window. A user double-tapping an ad produces two events with different IDs; that's a fraud/validity rule, not dedupe.
2. **Atomic state + output.** Flink snapshots operator state with checkpoint barriers and, with a transactional sink (Kafka transactions, added in Kafka 0.11 in 2017), commits the output only when the checkpoint commits. A crash rolls back to the last checkpoint and replays input without double-emitting. "Exactly-once" here means the effect on state and output, not that each event is processed once.

**Real-world example: Google Photon.** Google's ads pipeline has to join each click with the query/ad-serving event that produced it, across datacenters, before anyone can bill. Photon (Ananthanarayanan et al., SIGMOD 2013) does that join continuously and guarantees each click is joined at most once, even with workers in multiple datacenters processing the same click. Its trick is a shared **IdRegistry** replicated with Paxos: before emitting a joined click, a worker must register its `click_id` there; whoever registers first wins, and duplicates are dropped. It's lesson 11's idempotency key, made global with (lesson 13)'s consensus.

**A second example: Twitter's event pipeline (2021).** Twitter wrote about processing roughly 400 billion events per day (around 4 million per second) for interaction and engagement aggregation, the counts that feed ad revenue and data products. They had run a **Lambda architecture**: a batch path (Scalding on HDFS, results in Manhattan) for correctness plus a streaming path (Heron) for freshness, which meant two codebases that could disagree. They replaced it with a **Kappa**-style single streaming pipeline: Kafka events are remapped and relayed to Google Pub/Sub with at-least-once delivery, then a Dataflow job deduplicates and aggregates and writes to Bigtable. They reported latency around 10 seconds and throughput near 1 GB/s, with no event loss across restarts. It's the clearest public confirmation of the Lambda-versus-Kappa tradeoff below: keeping one streaming job plus a replayable log beat maintaining two separate systems.

**Tradeoffs and failure modes.**
- **Freshness vs completeness.** A short watermark delay gives fast dashboards and more late corrections; a long one gives stable numbers that lag. Many systems show a "provisional" real-time number and invoice from a later, settled one.
- **Stream vs batch truth.** The Lambda architecture (stream for fast, nightly batch for correct) works but means two codebases that can disagree, as Twitter found. Kappa (Jay Kreps, 2014) says keep one streaming job and reprocess by replaying the log. Either way, keep the raw log so you can recount.
- **Hot ads.** Partitioning by `ad_id` puts a Super Bowl ad on one partition (lesson 37). Pre-aggregate per worker (or split the key into `ad_id#N`) and merge downstream.
- **Dedupe state size.** Billions of IDs per day in keyed state is real memory. A TTL bounds it; a Bloom filter shrinks it but adds false-positive drops, which is undercounting you'll bill wrong on.
- **Watermark stalls.** One idle or lagging partition holds the global watermark back and windows stop firing. Mark idle sources, and alert on watermark lag, not just consumer lag.
- **At-least-once relays leak duplicates.** Twitter's Pub/Sub relay is at-least-once, so the Dataflow job still has to dedupe; never assume a "reliable" transport removes the need for idempotent aggregation.
- **Reconciliation.** Run a batch recount from the raw log and alert when it differs from the stream by more than a threshold. Disagreement is how you find the bugs above.

**When to use what.** Use a single streaming pipeline (Kappa) with a replayable log and periodic batch reconciliation as the default for countable, billable event streams; it avoids the two-codebases drift of Lambda, which Twitter abandoned for exactly that reason. Bucket by event time with watermarks whenever windows feed billing or pacing, and accept a provisional-then-settled model so dashboards stay fast while invoices stay correct. Make exactly-once a property of your *state and output* (dedupe on a stable id plus transactional sinks), not a promise that each event is handled once. And always keep the raw log, because the ability to recompute is what makes everything else recoverable.

## Try this

Add **budget pacing**: an advertiser sets a $5,000 daily cap, and you must stop serving their ads within about 30 seconds of hitting it, across 50 ad-server regions. Where does the running spend live, and is it read from your 1-minute aggregates or something faster? How much overspend do you accept, and how do you bound it when a region is partitioned from the counter? What happens to the clicks that arrive after you stopped serving but were caused by impressions shown before?

<details>
<summary>Compare your answer with one possible design</summary>

Maintain a fast deduplicated spend counter and push stop signals well within 30 seconds. Allocate bounded spend allowances from one authority across the 50 regions. A disconnected region stops when its allowance expires or runs out. Never reissue an allowance while it can still be spent.

For a hard cap, reserve maximum possible click liability before serving each eligible impression and release unused reservations after the attribution window. This can underdeliver badly. Otherwise set an explicit excess allowance and absorb valid late charges above the customer cap. Attribute delayed clicks to their original impressions and reconcile separately.

</details>

**Related lesson** · [30. Backpressure and load shedding](30-backpressure-load-shedding.md) · [All lessons](../README.md#lessons)
