**[agent draft — I haven't reviewed this text yet]**

# Status

## 2026-12-07 — Historical measurements complete

- **Historical observation.** The August 10 read-only prototype scanned
  one million mainnet blocks, sampled 950 candidate spends, and measured
  lineage resolution. The weighted estimate is about 0.54% of spends
  eligible for fast-forward in that window. Actual rebasing and
  stale-submission rates still need live observation.
  [Measurements](measurements.md)
- **Live observation.** A local read-only observer prototype passed
  replay tests. A live run against a synced node is pending. This is
  the next step before active resolver experiments.
  [Pathway](pathway.md)
- **Rollout.** Resolver rebasing, annex admission and relay, replacement
  policy, and the measured transition off node fast-forward remain
  planned.

## Upstream context

The optional fast-forward setting in
[#21284](https://github.com/Chia-Network/chia-blockchain/pull/21284)
is still a draft. It could support a controlled trial. The design still
needs the resolver and relay changes documented in the pathway.

New databases stopped creating `coin_parent_index` in
[#21432](https://github.com/Chia-Network/chia-blockchain/pull/21432).
The historical prototype measured indexed cold-start lookups. A live
resolver needs a recovery path for fresh databases.

The [code-surface map](code-map.md) records the original audit and the
November code-location check. Recheck affected code when implementation
starts.
