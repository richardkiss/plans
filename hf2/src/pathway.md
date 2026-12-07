# Pathway

The generator format, builder, and node integration have landed. The next
network milestone is testnet11 activation at height 5,086,000. PR status
was checked on December 7, 2026.

## Merged

| PR | What | Merged |
|----|------|--------|
| [clvm_rs #708](https://github.com/Chia-Network/clvm_rs/pull/708) | The serde_2026 format itself | 2026-05-19; released as clvmr 0.18.0 |
| [chia_rs #1435](https://github.com/Chia-Network/chia_rs/pull/1435) | `generator_interned_weight()` exposed to Python | 2026-05-20 |
| [chia_rs #1456](https://github.com/Chia-Network/chia_rs/pull/1456) | Versioned `FullBlock` wire format (Arvid's; framing only — see E4) | 2026-06-10 |
| [chia_rs #1436](https://github.com/Chia-Network/chia_rs/pull/1436) | `InternedBlockBuilder` — the conservative builder | 2026-07-02 |
| [chia_rs #1437](https://github.com/Chia-Network/chia_rs/pull/1437) | serde_2026 wiring into chia_rs (`node_from_bytes_auto` etc.) | 2026-07-16 |
| [chia_rs #1438](https://github.com/Chia-Network/chia_rs/pull/1438) | `INTERNED_GENERATOR` consensus path + strict serde_2026 enforcement | 2026-08-03, approved by Arvid |
| [chia_rs #1501](https://github.com/Chia-Network/chia_rs/pull/1501) | Correct `transactions_generator_buffer` type (Arvid's) | 2026-08-04 |
| [chia_rs #1502](https://github.com/Chia-Network/chia_rs/pull/1502) | New cost model (Arvid's) | 2026-08-06 |
| [chia-blockchain #21249](https://github.com/Chia-Network/chia-blockchain/pull/21249) | New full block format and cost model (Arvid's) | 2026-08-19 |

| [chia-blockchain #21405](https://github.com/Chia-Network/chia-blockchain/pull/21405) | Retype `BlockGenerator.program` to raw bytes | 2026-09-18 |
| [chia_rs #1511](https://github.com/Chia-Network/chia_rs/pull/1511) | serde_2026 builder output and explicit-format readers | 2026-09-25 |
| [chia_rs #1522](https://github.com/Chia-Network/chia_rs/pull/1522), [#1525](https://github.com/Chia-Network/chia_rs/pull/1525) | Drop the CLVM quote wrapper and rename the flag to `INTERNED_SPEND_LIST` | 2026-10-06 and 2026-10-07 |
| [chia_rs #1527](https://github.com/Chia-Network/chia_rs/pull/1527) | Check that mempool and block costs agree | 2026-10-09 |
| [chia-blockchain #21522](https://github.com/Chia-Network/chia-blockchain/pull/21522) | Wire the interned builder and tree-hash generator commitments into the node | 2026-10-27 |
| [chia_rs #1562](https://github.com/Chia-Network/chia_rs/pull/1562), [#1559](https://github.com/Chia-Network/chia_rs/pull/1559) | Cache atom hashes and correct the serde_2026 size bound | 2026-11-05 and 2026-11-11 |
| [chia_rs #1543](https://github.com/Chia-Network/chia_rs/pull/1543) | Expose `reencode_2026` in Python | 2026-11-23 |
| [chia-blockchain #21818](https://github.com/Chia-Network/chia-blockchain/pull/21818), [#21812](https://github.com/Chia-Network/chia-blockchain/pull/21812) | Set the testnet11 fork height and adopt released `chia_rs` 0.56.1 | 2026-12-03 and 2026-12-04 |

\#1438 is the consensus-critical one: it's where the prefix became
mandatory ([Evidence](evidence.md)) and where classic blobs start failing
with `SerializationError` under the flag.

\#21249 changed the ground under the exit side of this plan (see "Closed,
superseded" below): v1 blocks steal dead bits of the `Option<Program>`
prefix byte for a version field (historical blocks are untouched — their
bytes already read as v0; old parsers reject v1 cleanly), and carry the
generator as raw bytes in a new `transactions_generator_buffer` field —
no ref list in v1. `validate_tx_generator()` requires v0 before, v1 at or
after `HARD_FORK2_HEIGHT`.

## Closed or superseded

- [chia_rs #1439](https://github.com/Chia-Network/chia_rs/pull/1439)
  proposed widening `Program` to handle serde_2026. The raw-byte generator
  field made that change unnecessary. #1511 shipped emission and explicit
  format readers instead.
- [chia-blockchain #20800](https://github.com/Chia-Network/chia-blockchain/pull/20800)
  was the early node wiring draft. The wire-format change in #21249
  superseded its architecture, #21405 resolved the generator type issue,
  and #21522 landed the wiring. The alternative
  [#21498](https://github.com/Chia-Network/chia-blockchain/pull/21498) was
  closed in favor of #21522.
- [chia_rs #1500](https://github.com/Chia-Network/chia_rs/pull/1500) was
  closed after #1511 landed explicit readers.
- [chia_rs #1499](https://github.com/Chia-Network/chia_rs/pull/1499)
  proposed optional consensus framing. The strict prefix rule remains.
- [chia_rs #1418](https://github.com/Chia-Network/chia_rs/pull/1418) and
  [#1413](https://github.com/Chia-Network/chia_rs/pull/1413) were early
  drafts superseded by the smaller PRs above.

## In flight

| Work | PR | Scope |
|------|----|-------|
| Builder estimates interned vbytes per batch | [chia_rs #1565](https://github.com/Chia-Network/chia_rs/pull/1565) | Farmer-side builder fix |
| Reset the builder after successful finalization | [chia_rs #1491](https://github.com/Chia-Network/chia_rs/pull/1491) | Builder lifecycle |
| Expose the existing Rust size bound to Python | [chia_rs #1601](https://github.com/Chia-Network/chia_rs/pull/1601) | Python binding |
| Check the generator byte length before computing its root | [chia-blockchain #21654](https://github.com/Chia-Network/chia-blockchain/pull/21654) | Node validation hardening using the bound already enforced by the runner |
| Store and relay a smaller encoding of validated generators on the live block paths | [chia-blockchain #21590](https://github.com/Chia-Network/chia-blockchain/pull/21590) | Local storage and relay policy |
| Exercise declared-cost validation and encoding size limits | [chia-blockchain #21586](https://github.com/Chia-Network/chia-blockchain/pull/21586), [#21655](https://github.com/Chia-Network/chia-blockchain/pull/21655) | Tests |

## Activation and follow-up

Testnet11 is configured to activate HF2 at height 5,086,000. Mainnet
activation height is still unset. Use the configured height when
checking activation, since the calendar date depends on block production.

Review the runtime PRs and tests above independently. The pre-hash check
uses a temporary Python implementation of the size bound and can share
the Rust implementation once the binding is released. The node
re-encoding PR uses the released `reencode_2026` API.

After activation, revisit legacy generator code as the remaining
pre-fork callers are retired. Keep the experimental anytime builder
parked until measurements justify it. See [Target design](target.md).
