**[agent draft — I haven't reviewed this text yet]**

# Measurements

The R1 prototype ran against a read-only mainnet database on August 10,
2026. It measured confirmed chain history. Live mempool observation is
a separate step.

Window: heights 7,581,859–8,581,859 (the last 1,000,000 blocks, about
8 months). `chia_rs` 0.47.0 from PyPI, unmodified. The database was opened
read-only.

## How R1 works

Three passes:

1. **Lineage scan.** Two of the `ELIGIBLE_FOR_FF` conditions are visible
   in `coin_record` alone: the spent coin has an odd amount, and the spend
   recreates its own puzzle hash. Chaining coins that satisfy both through
   `coin_parent` gives every singleton-shaped lineage that moved in the
   window, with no CLVM. This is a superset of real FF lineages.
2. **Eligibility sample.** A stratified sample of continuation spends from
   pass 1. For each, I pull the real puzzle reveal and solution out of the
   confirming block (`get_puzzle_and_solution_for_coin2`) and ask
   `chia_rs`'s `supports_fast_forward`. That's the ground truth.
3. **Resolver.** Given a stale coin ID, walk forward to the current unspent
   tip with two point queries per hop (`coin_parent`, `puzzle_hash`). No
   lineage index; this is the lookup GFF wants the node to stop doing
   (`get_unspent_lineage_info_for_puzzle_hash`, N3c).

## Estimated FF eligibility

| | |
|---|---|
| Spends in window | 8,945,669 |
| Singleton-shaped continuation spends (pass 1) | 665,192 (7.4%) |
| Lineage chains of length ≥ 2 | 97,477 |
| Sampled continuation spends checked with CLVM | 950, 0 errors |
| …of which `ELIGIBLE_FOR_FF` | 48 (5.05%, unweighted) |

The sample was stratified by chain length, so the raw 5.05% isn't the
population rate. Eligibility goes up with chain length:

| Chain length | Share of continuation spends | Sampled | Eligible |
|---|---|---|---|
| 2–5 | 16.8% | 300 | 8 (2.7%) |
| 6–50 | 18.6% | 300 | 17 (5.7%) |
| 51–1000 | 31.6% | 300 | 17 (5.7%) |
| 1001+ | 33.1% | 50 | 6 (12%) |

Weighting each stratum by its share gives about 7.3% of continuation
spends, or **about 0.54% of all spends in the window**. That is roughly
48,000 spends in eight months. Sampling uncertainty is substantial,
especially in the longest-chain stratum, which has 50 observations.

The sample has yet to be attributed to specific products or puzzle
types.

## How deep a resolver has to walk

Over all 97,477 chains: median length 2, p90 6, p99 74, **max 35,009**.
The long tail is real. 8,853 chains still have an unspent tip.

That depth only matters for a cold start (resolving an old stale
reference). A resolver that follows the tip block by block does constant
work per block. R2 should do that.

## Resolution latency

60 real lineages resolved end to end, 1 to 25,953 hops:

- Per hop: about 1.1 ms (two indexed SQLite point queries on a 230 GB
  database with other readers).
- End to end: median 66 ms, mean 1.1 s, max 20.7 s. The mean and max come
  from the handful of very long lineages.

## Known gaps

- **Node-FF firing rate: not measured.** How often a confirmed block
  contains a rebased spend that differs from the one that was gossiped.
  That's the direct evidence for whether in-node FF matters on mainnet
  today, and it needs a live node or a gossip peer.
- **Born-stale frequency: not measured.** Same reason. This is the number
  that sizes how much the annex matters.
- **Ambiguous continuations.** 17,694 continuation spends (2.7%) have more
  than one child with the parent's puzzle hash. R1 picks the first one
  found. A live resolver must validate singleton identity and continuation before
  rebasing; selecting a plausible child is insufficient.
- **`coin_parent_index` is going away.** chia-blockchain #21432 (merged
  2026-10-01) stops creating it in new databases. R1's cold-start walk
  depends on it, so these timings apply to the indexed database used here. A live resolver
  needs a recovery strategy for fresh databases as well as tip-following.
- **Resolver coverage** (the N2 → N3 gate) needs R2.

## Remaining work

- FF traffic by product (puzzle attribution) — from the existing results.
- Born-stale frequency and node-FF firing rate — needs a live node.
- Resolver coverage of observed FF traffic — R2.

These are observations and estimates from the candidate scan, not a census of
all eligible spend shapes or evidence of actual node rebasing. The
[Pathway](pathway.md) separates this completed historical work from live
observation and active resolver tests.
