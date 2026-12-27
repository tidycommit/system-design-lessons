# 42. Case study: stock exchange matching engine

_Sent 2026-12-12_

## Who gets filled first at the same price?

1. At $10, seller A offers three units, then seller B offers four. A buyer arrives willing to pay up to $10 for five units.
2. Under price-time priority the buyer takes A's three first, then two from B. B has two units left.
3. Reversing the arrival order changes who gets the partial fill. Replaying the same input sequence must reproduce both trades and the remaining quantity.

## How it works

**The problem.** An exchange takes buy and sell orders for thousands of symbols and has to decide, deterministically and fairly, who trades with whom and at what price. Every participant must see the same outcome, nothing can be lost after it's acknowledged, and latency is measured in microseconds. It's a good case study because the winning design runs against most distributed-systems instincts: the core is **one thread, in memory, per partition**.

**Requirements (rough).** Limit and market orders, cancels, and amends. Price-time priority: best price first, and at the same price, first come first served. Ack in well under a millisecond, a public market data feed, a durable audit trail, and recovery with zero lost acknowledged orders.

**The shape.**

```mermaid
flowchart LR
  C[Brokers] --> GW[Order gateways<br/>auth, validation,<br/>pre-trade risk]
  GW --> SEQ[Sequencer<br/>one total order<br/>per partition]
  SEQ --> J[(Journal +<br/>replica)]
  SEQ --> ME[Matching engine<br/>single thread,<br/>in-memory order books]
  ME --> EX[Execution reports<br/>to brokers]
  ME --> MD[Market data<br/>multicast]
  ME --> CL[Clearing /<br/>post-trade]
```

- **Gateways** are stateless-ish and horizontally scaled. They do cheap checks (session, symbol, price bands) and pre-trade risk limits before anything reaches the core.
- **The sequencer** stamps every inbound event with a sequence number. From there on, the order of events *is* the truth.
- **Journal before you match.** The event is written to a journal and copied to a replica before (or in lockstep with) the engine applying it. The engine is then a pure function: same input sequence, same trades. Recovery = load a snapshot + replay the journal. A hot standby replays the same stream and stays a few microseconds behind.
- **The order book** per symbol is two sides (bids, asks), each a sorted map from price level to a FIFO queue of orders, plus a hash map from order_id to its node so cancels are O(1). An incoming buy crosses the best ask while price allows, filling FIFO within each level; any remainder rests on the book.
- **Partition by symbol.** Symbols don't interact, so each engine owns a set of symbols. No locks, no cross-partition transactions on the hot path.
- **Outputs** (fills, book updates) are themselves sequenced events. Market data goes out over UDP multicast with sequence numbers, so a subscriber that sees a gap asks a retransmit service instead of the feed slowing down for it.

**Real-world example.** LMAX, a London FX exchange, published its design (Martin Fowler's 2011 write-up "The LMAX Architecture"). Its business logic runs on a single Java thread entirely in memory and handled around 6 million orders per second. Input events are journaled and replicated by separate consumers on a lock-free ring buffer (the Disruptor) before the business logic sees them, and state is rebuilt by event sourcing from snapshots plus replay. Nasdaq's feeds show the outbound side: ITCH is a sequenced market data protocol carried over MoldUDP64 multicast, with gap-fill on request.

**Tradeoffs and failure modes.**
- **Single thread = a hard ceiling per partition.** It's fast because there's no contention, but one hot symbol (a meme stock day) can't be split further without breaking price-time priority. You size for the hottest book, not the average.
- **Determinism is fragile.** Anything that differs on replay breaks recovery and the standby: reading the wall clock, hash map iteration order, floating-point prices. Use integer ticks, and put time into the event at the sequencer.
- **Journal latency is the real ack latency.** Ack after the local write only and you can lose acknowledged orders on failover. Ack after the replica confirms and you pay a network round trip. Most venues pay it and co-locate the replica.
- **Failover must not fork the sequence.** Two engines both believing they're primary means two different trade histories. You need fencing (lesson 32) or a single arbiter.
- **Fairness is a product decision.** FIFO rewards raw speed, which leads to colocation races. Some venues add speed bumps (IEX's 350 µs delay) or periodic batch auctions instead.
- **Risk checks belong upstream.** Knight Capital lost about $440M in roughly 45 minutes in August 2012 from a bad deployment that sent runaway orders. Exchanges and brokers now enforce order-rate limits, position limits, and kill switches at the gateway so a broken client can't swamp the engine.

## Try this

You run the matching engine for 5,000 symbols on 8 partitions. Every morning one symbol does 40% of all messages for the first 10 minutes. You can't split a book across threads. What do you change: partition assignment, gateway throttling, message design (e.g., cancel-replace vs. separate cancel + new), or an opening auction? And how would a hot standby take over mid-burst without losing or duplicating a single fill?

<details>
<summary>Compare your answer with one possible design</summary>

Give the busy symbol a partition of its own. The other seven average about 8.6% each if balanced. The hot worker still has to sustain 40% of total arrivals. Bound gateway queues, protect cancel capacity and use replace commands with explicit priority rules. An auction changes trading rules and needs separate agreement.

Replicate an ordered input log durably before acknowledging acceptance. Replay committed entries on a standby with deterministic fill IDs derived from sequence and fill number. Fence the old leader before takeover, restore pending outputs and deduplicate downstream by fill ID. Test a crash after sending a fill but before recording delivery.

</details>

**Related lesson** · [13. Consensus](13-consensus-raft.md) · [All lessons](../README.md#lessons)
