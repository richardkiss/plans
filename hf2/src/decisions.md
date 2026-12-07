# Decision log

Dated decisions with the reasoning, then what's still open.

## 2026-02 — Single activation at `HARD_FORK2_HEIGHT`

`INTERNED_GENERATOR` activates at `hard_fork2_height` with the rest of the
HF2 bundle, not at its own height. This is the established pattern —
features get flags, all flags flip at one master height — and the HF2
features genuinely depend on each other. A separate
`hard_fork_tree_generator_height` constant existed in an early branch and
was dropped from the activation logic. Settled.

## 2026-07 — The generator is data, not a program

Post-fork the blob is taken verbatim: tree hash is identity, cost is the
interned tree. No quote wrapper, no `check_generator_quote`. Corollary
that shaped every PR since: **flag-off behavior stays byte-identical to
deployed nodes** — no new code paths when `INTERNED_GENERATOR` is unset,
so post-fork design shifts can't force re-audits of shipped behavior.
Settled.

## 2026-07 — The prefix is mandatory consensus

The misparse check (E1/E2 in [Evidence](evidence.md)) settled the
question raised on
[#1438](https://github.com/Chia-Network/chia_rs/pull/1438): the body
behind the prefix parses "successfully" as garbage under old
deserializers, so the prefix is the *only* thing that makes old parsers
fail at byte one instead of executing noise. It's a load-bearing
consensus rule, not decoration. Settled — this argument carried the
review.

## 2026-07-29 — #1499 closed: no generous parsing at the consensus boundary

[#1499](https://github.com/Chia-Network/chia_rs/pull/1499) would have
accepted bare (prefix-stripped) serde_2026 bodies in
`run_block_generator2`. Closed unmerged, for three reasons:

1. The wire audit (E4) showed strict `run_block_generator2` is the *only*
   prefix enforcement anywhere — there is no separate wire check to fall
   back on. Generosity there would have made bare bodies consensus-valid
   on the wire: adversarial farmers could mint blocks that silently
   misparse in old parsers, and blocks become byte-malleable again.
2. It directly undermines the fail-fast argument that justified the
   prefix in the first place.
3. "Add generosity later if needed" only works *before* activation —
   once the flag is live, going strict→generous is rule-loosening (a
   chain-split risk) — except at layers consensus doesn't see (below).

What survived from that work: the structural-unambiguity proof (E3) and
the wire audit itself.

## 2026-07-29 — Store-side strip/prepend stays possible, node-locally

Because the post-fork header commits to the tree hash, framing at rest is
storage policy ([Target design](target.md)). A node may later strip the
prefix in its block DB and prepend on read — provably safe by E3, purely
node-local, no consensus change. Caveat kept visible: any such relaxation
must reject framing failures at the message level, never cache them as
block invalidity keyed by header hash. Settled as an option, not
scheduled.

## 2026-07-29 — Error type: reuse `EvalErr::SerializationError`

Arvid's call on #1438, and the right one: a post-fork classic blob fails
with the same error the non-interned path already uses for undecodable
bytes. No new error variant; Python-visible code unchanged. Done in
`616e4863`. Settled.

## 2026-07 — Conservative builder ships first

Two builders exist on purpose ([Target design](target.md)): the simple
synchronous `InternedBlockBuilder` is the default; the aggressive anytime
builder is parked (`park/block-2026-builder-optimization`) until proven.
Chain-stall risk from an unproven aggressive builder outweighs its
throughput upside on day one. Settled.

## 2026-07-09 — Activation is separate from the generator work

The generator changes are gated by the shared HF2 activation height.
Testnet11 now has a configured height of 5,086,000.
[chia-blockchain #21818](https://github.com/Chia-Network/chia-blockchain/pull/21818)

## 2026-07-16 — The blob size cap is derived from cost constants

No `MAX_GENERATOR_SIZE`-style constant and no separate max-atom-length
constant for serde_2026. `max_canonical_blob_size(max_cost, cost_per_byte)`
computes the largest wire size any cost-valid tree can have, and the same
value serves as the per-atom cap (an atom of length L forces a blob of at
least L bytes). Landed in
[#1437](https://github.com/Chia-Network/chia_rs/pull/1437). See
[Target design](target.md#size-bound-a-function-not-a-constant). Settled.

## 2026-08-13 — The builder never carries an emission-format flag

`InternedBlockBuilder` always emits serde_2026; there is no
`serde_2026=True/False` switch on it. Its interned-vbyte cost model is
only correct post-fork, and post-fork serde_2026 is the only legal
encoding — a classic-emission mode on this builder would just be a way to
build invalid blocks. Settled.

## 2026-08-24 — `Program` never learns serde_2026; #1439 replaced by #1511

Reading Arvid's merged work
([#1501](https://github.com/Chia-Network/chia_rs/pull/1501)/
[#1502](https://github.com/Chia-Network/chia_rs/pull/1502) in chia_rs,
[#21249](https://github.com/Chia-Network/chia-blockchain/pull/21249) in
chia-blockchain) settled the architecture: v1 blocks carry the generator
as raw bytes (`transactions_generator_buffer`), with the version known
from the block itself. Under that architecture the only code anywhere
that wraps generator bytes into a `Program` is chia-blockchain's exit-side
reader, and only because of a type it could fix directly (the
`BlockGenerator.program` blocker below) — so `Program`, the
general-purpose type used for puzzles and solutions everywhere else,
never needs to carry serde_2026 at all. Ruling: it doesn't, ever. #1439
(which had widened `Program::parse` to accept serde_2026) is superseded by
[#1511](https://github.com/Chia-Network/chia_rs/pull/1511), which is
emission plus explicit-format readers only — `Program` stays
byte-identical to main. Settled.

## 2026-08-24 — No sniffing, anywhere

Consensus never wants "accept either" — verified empirically, not just
argued: no consensus call site in the pinned chia_rs wheel calls a
prefix-sniffing function, and the wiring draft (chia-blockchain,
`hf2-wiring` branch) confirmed every exit-side call site also has
`block.version` or a fork-height comparison in hand already, so none of
them need to guess from the byte prefix either. The one sniffing helper
that had been built for this purpose, `node_from_bytes_auto` (and its
tree-hash counterpart `tree_hash_auto`), was deleted in
[#1511](https://github.com/Chia-Network/chia_rs/pull/1511)'s 2026-08-27
amendment rather than shipped — replaced by non-sniffing, explicitly-named
functions (`node_from_bytes_2026_trusted`, `tree_hash_2026`). Settled.

## 2026-08-24 — `generator_root` post-HF2 is the tree hash

After HF2, the commitment is the generator's tree hash. Before HF2, it
is the hash of the serialized bytes. This landed in
[chia-blockchain #21522](https://github.com/Chia-Network/chia-blockchain/pull/21522)
after
[#21405](https://github.com/Chia-Network/chia-blockchain/pull/21405)
changed `BlockGenerator.program` to raw bytes.

## 2026-10-07 — The fork flag is `INTERNED_SPEND_LIST`

The serialized blob holds the spend list without the CLVM quote
wrapper, and the flag name now reflects that.
[chia_rs #1522](https://github.com/Chia-Network/chia_rs/pull/1522) ·
[chia_rs #1525](https://github.com/Chia-Network/chia_rs/pull/1525)

## Open questions

- **Mainnet activation height.** The current network constant remains a
  placeholder. Testnet11 has its own activation height.
- **Follow-up changes.** See the review list in [Pathway](pathway.md#in-flight).
