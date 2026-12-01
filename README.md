# pull-out-game

**How much is Hyperliquid’s “cancels first” rule worth?**

Most financial exchanges process trades on a first-come, first-served basis. Hyperliquid—a major crypto exchange—uses a different rule: inside each batch of transactions, **cancellations always run before new orders**, even if the new order was sent first.

This project rebuilds Hyperliquid’s trading system from live public data and replays real market history with and without that rule to measure what it is actually worth.

---

## Why This Rule Matters

When a price suddenly moves, a race breaks out:
* A **seller** who posted an old price rushes to **cancel** it before losing money.
* A **buyer** rushes to **grab** that outdated price before it disappears.

If both messages arrive in the same batch, normal exchanges let whoever clicked first win. On Hyperliquid, the seller’s cancel automatically jumps the line—saving the seller from a bad trade, while the buyer misses out or trades against the next seller in line instead.

---

## How We Measured It

1. **Recorded live markets:** Because full historical order data isn’t freely available, we continuously recorded real-time Bitcoin and Ethereum trading activity on Hyperliquid.
2. **Rebuilt the exchange:** We built a simulation of Hyperliquid’s matching rules and checked it against real trades, reaching **~91% of the maximum accuracy possible** from public data.
3. **Replayed history twice:** We ran the exact same market activity under Hyperliquid’s real “cancels first” rule and again under a normal “first-come, first-served” order, then measured how prices moved over the next 10 seconds to see who gained and who lost.

---

## What Was Found

* **The rule is real and visible in the data:** Turning off “cancels first” makes our simulation match real exchange trades noticeably worse—by 3.6 percentage points overall, and 6–8 points on the specific batches where orders changed places.
* **Worth about $0.10 to $0.17 per batch:** To the traders who cancel, that protection averages roughly 10 to 17 cents per block (a fraction of a second of trading)—on the order of **$100,000 to $200,000 per day** if our sample reflects typical activity.
* **Almost all of the value happens during sudden price swings:** Across nearly 2,300 tested windows, **71% of the total value came from just 10 short bursts** of fast market movement, not quiet trading.
* **Who pays for it:** Buyers who miss out on stale prices, and the next sellers in line who absorb those trades instead.

---

## Limitations

* **Short time window:** Results come from a few days of live recorded data; daily estimates assume those days are typical.
* **Estimated send times:** Exact click times aren't published on-chain, so original arrival order is estimated from transaction timestamps.

---

## Exploring This Repo

* **Interactive visual walkthrough:** Open [`viz/index.html`](viz/index.html) in a browser to see how the ordering race works step by step.
* **Full research write-ups:** Detailed methodology and numbers live in [`docs/`](docs/).
* **Code:** The simulation engine is implemented in Python ([`engine_py/`](engine_py/)) with a faster Rust mirror ([`replay_core/`](replay_core/)).
