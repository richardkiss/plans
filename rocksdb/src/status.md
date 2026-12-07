**[agent draft — I haven't reviewed this text yet]**

# Status

Living page. Dated entries, newest first.

## 2026-12-07 — Explorer and archive interfaces merged

- **S5a is complete.** `HintStore` implements the explorer interface, and
  the full node routes the first set of explorer queries through it. Exact coin-ID
  lookups stay on `CoinStore`.
  [Explorer interface #21693](https://github.com/Chia-Network/chia-blockchain/pull/21693) ·
  [Explorer routing #21746](https://github.com/Chia-Network/chia-blockchain/pull/21746)
- **S5b is in progress.** The block archive interface merged December 1.
  The coin-store startup check is open for review. Store injection,
  remaining explorer callers, and the SQL move are stacked as drafts.
  [Archive interface #21775](https://github.com/Chia-Network/chia-blockchain/pull/21775) ·
  [Startup check #21776](https://github.com/Chia-Network/chia-blockchain/pull/21776) ·
  [S5b draft stack](pathway.md#store-interfaces)
- SQLite remains the backend. The
  [consensus transition](s10-contract.md) and chain-index work are later
  stages of the migration.

## 2026-11-03 — Plan revised after review; S7 in review, S9 parked

- **S7 (#21179) is out of draft and in review.** It now also converts
  `ValueError`/`KeyError` from header fetches into `StaleChainViewError`
  when the pin went stale mid-fetch, following review comments.
- **S9 (#21455)** is open as a draft, rebased on main. It's parked until a
  reader needs the chain index (see the [decision log](decisions.md)).
- An in-node fill for the chain index was prototyped. [Migrations](migration.md)
  describes the simpler batch copy to use instead if S11 goes ahead.
- [Target](target.md), [invariants](invariants.md),
  [pathway](pathway.md), [migrations](migration.md) and
  [benchmarks](benchmarks.md) were revised after an independent review.
  The [audit](blockheightmap-audit.md) verdict was rewritten. The
  [decision log](decisions.md) has the summary.
- New page: the [S10 transition contract](s10-contract.md), written so S10
  can be implemented and reviewed against it.
- New steps S5a and S5b (revised 2026-11-11): an explorer interface, then
  the coin, block and explorer stores injected into `FullNode`, with
  `DBWrapper2` given to the SQLite implementations where the node is
  assembled. The goal is that any store, the archive included, could move
  to RocksDB later without the higher levels noticing
  ([pathway](pathway.md)).
- Archive durability (A) is decided: repair at startup by walking the
  peak back until the archive has every block, with no extra fsync
  ([target](target.md#the-archive-and-recovery)).
- Explorer queries on a RocksDB node (B) are decided: S15 is a
  restricted validator mode until S16 lands
  ([target](target.md#explorer-queries-move-out)).
- The SQLite checkpoint layout (C) is decided: same file,
  `database_version` bumped to 3, coin table renamed, a replay tool to go
  back, and no VACUUM by default ([migrations](migration.md)).

## 2026-09-16 — Renewed priority; Stage 2's first PR lands; two old stale PRs closed

- Upstream interest picked back up after a summer of HF2 taking priority;
  keeping at least one PR in flight from here.
- **#21180 (S6, `snapshot()` on CoinStore) merged** — the first Stage-2 PR
  to land on main, within the hour of undrafting. #21179 (S7, `ChainView`)
  is still draft: everything is green except one real Coverage gap in
  `weight_proof.py`, tracing to a guard (`ses_height > view.peak_height`)
  that's now unreachable since the surrounding loop already filters
  heights — pending a delete-vs-`pragma` call before it can undraft.
- Two PRs that predate this project, [#20566](https://github.com/Chia-Network/chia-blockchain/pull/20566)
  (the earlier monolithic ConsensusStore refactor) and
  [#20443](https://github.com/Chia-Network/chia-blockchain/pull/20443)
  (a `rocks_pyo3`-based db_v3 placeholder), were closed as superseded by
  this pathway — the 2026-07-15 entry below said they were "meant to be
  superseded"; now they are.
- Stage 3's first rung, S9 (the `chain_index` dual-write table), has been
  implemented and tested against current main but isn't pushed or opened
  as a PR yet.
- The WPv2 MMR manager (`BlockchainMMRManager`, a second in-RAM
  implicit-peak structure alongside the height map, dormant until HF2
  activates) needs the same bounded/persisted treatment S13 gives the
  height map before HF2 lands. Its author has been asked; no response yet.

## 2026-07-27 — Stage 1 landed; first read-view PRs open

- The [pathway](pathway.md) got rewritten from the original five-step
  outline into the staged ladder it turned into in practice (S0–S17).
  Biggest structural change: the peak/chain-index migration happens
  *before* HF2, on SQLite; only the physical split and the new backends
  wait for the fork.
- Stage 1 (hygiene + the tach exception) is done: #21165 (raw `hints` SQL
  moved into `HintStore`), #21167 (dead `BlockHeightMapProtocol` deleted),
  #21168 (`CoinStoreProtocol` slimmed 15 → 6 methods), #21169
  (`BlockStoreProtocol`; `chia.consensus` no longer imports
  `chia.full_node`) are merged; #21166 (compactification writes behind a
  `BlockStore` method) is approved and waiting on the merge pipeline.
- Stage 2 opened as two draft PRs. #21180 adds `snapshot()` to `CoinStore`:
  a consistent read view — something the node today has in exactly one
  place, so consistency is being *added*, not preserved. #21179 adds
  `ChainView`, pinning chain-index reads to one block; weight-proof
  creation converts to it, closing a latent bug where a reorg during proof
  creation could silently mix blocks from two chains into one proof.

- New page: [Atomicity invariants](invariants.md) — the audit of every
  write-transaction site in the node, verified against main at `54201dc53`.
  Exactly one cross-store write transaction exists (`_reconsider_peak`,
  plus its simulator twin), and the peak/chain-index migration dissolves
  it. This is the reference for the atomicity question from #19799/#19949;
  migration PRs cite it rather than re-arguing in-thread.

## 2026-07-23 — Multi-block WriteBatch: doesn't pay

- The `SPIKE_BATCH_BLOCKS=100` re-run of both rocks backends finished:
  8% *slower* for `rocks`, 3% slower for `rocks-lean` than per-block
  batches. Most of the loss is in the dust segments, where per-block
  WriteBatches were already big. Details in [Benchmarks](benchmarks.md).
  Per-block WriteBatch stays the design; MultiGet key batching stays
  (that one pays).

## 2026-07-21 — Full-mainnet replay complete

- The full-history replay (heights 0–8.58M, 408.55M coins) finished for
  three backends: `rocks` 14.8 h, `rocks-lean` 12.9 h, `sqlite-consensus`
  101.1 h. Full-chain gap is ~7–8x on wall time, ~10x in the dust
  segments. Results, plots, and caveats in [Benchmarks](benchmarks.md).
- Skipped `sqlite-full` — it extrapolates to over a week and wouldn't
  show anything `sqlite-consensus` doesn't.
- MultiGet batching of spent-coin lookups, measured against a sequential
  baseline: 1.16x wall-clock to height 4.9M. Real but modest.
- Next experiment: multi-block WriteBatch (`SPIKE_BATCH_BLOCKS=N`) —
  apply N blocks as one atomic batch. Amortizes per-block overhead, feeds
  MultiGet bigger key sets, and cross-block ephemeral coins (created and
  spent inside the window) never touch the DB. Undo info stays per-block,
  so rewind granularity is unchanged. Rocks backends re-run starting now.

## 2026-07-15 — Spike complete; Phase 1 in progress

- Full-mainnet benchmark underway. Extraction of all 8.5M blocks (~408M
  coins) is running now; the ~2-day four-backend replay follows. This will
  replace the "stops at height 1M" caveat with measured numbers.
- Correction: [host-1](bench-host.md) is NVMe-backed, not HDD as first
  believed (the VM reports its disk as rotational). Benchmark caveats
  updated; the spinning-disk story needs a real-HDD run.
- Benchmark spike complete. Four backends replayed to height 1M on
  [host-1](bench-host.md) (NVMe-backed VM, 15 GB RAM).
  Headline: ~40x engine gap, widening; `rocks-lean` wins every axis. Full
  results and caveats in [Benchmarks](benchmarks.md). The harness is in this
  repo
  ([`rocksdb/spike/`](https://github.com/richardkiss/plans/tree/main/rocksdb/spike))
  and runs in one line via `uvx`.
- Reorg archeology complete. All-of-mainnet orphan analysis supports
  delete-spent-coins; see the [decision log](decisions.md).
- Phase 1 (protocols) in progress. The `store-split` worktree has the
  protocol slimming and type-narrowing done, but it's ~492 commits behind
  main, and `snapshot()` / `CoinStoreSnapshot` — the key abstraction — is
  *not* implemented yet. No PR opened; the stale upstream PRs #20566 and
  #20443 are still open and meant to be superseded.
- HF2 (the external dependency gating steps 3–5 of the
  [pathway](pathway.md)) is active priority 1 upstream.

## 2026-07-14 — Direction set

- Goal confirmed: land RocksDB upstream (phased, reviewable), not just a
  local performance proof.
- Binding decision made (rocksdict); two-DB split rejected; benchmark spike
  spec'd and launched. See the [decision log](decisions.md).
