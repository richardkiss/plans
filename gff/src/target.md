# Target design

The full node admits ordinary transactions and relays a bounded pool of
conflicting bundles. Permissionless resolvers track singleton state, rebase
stale spends, compose work, and submit ordinary valid bundles. The rebase tools
remain in `chia_rs`. This changes mempool policy, not consensus.

## The node and annex

The end-state mempool has no singleton-specific lineage lookup, rebasing, or
new-peak refresh. An annex holds and relays conflicting bundles so resolvers can
discover work even when it arrives after its referenced coin was spent.

`ConflictTxCache` is a starting point, not a complete annex. The proposed
admission boundary is that every removal is unspent or spent within a bounded
recent window. The design also needs validation rules, replay protection,
expiry, per-coin limits, and global cost, memory, and bandwidth limits.

Declared fees may help rank bundles. They do not pay for annex admission;
validation and relay costs need explicit bounds. Parameters and message flow
will be chosen through local and multi-node tests.

## Resolvers

A resolver follows verified singleton continuations, retains pending work, and
uses the existing keyless rebase primitives. It handles restart and reorgs,
deduplicates retries, and assembles chunks that fit in blocks. Companion spends
and signatures constrain what can be composed; tests must preserve the user's
intended executions.

Deployers have an incentive to operate resolvers for their own contracts.
Gossiped annex traffic allows anyone to participate without a privileged
endpoint. Coverage and outage recovery are rollout requirements.

## Replacement policy

Replacement must account for the fees and cost of compositions while preserving
anti-churn, pinning, timelock, and replay protections. One candidate is:

```text
fee_new - fee_old > marginal_FPC * max(0, cost_new - cost_old) + MIN_INCREASE
```

Here `marginal_FPC` represents the opportunity cost of additional block space.
Setting it to zero when space is available would reduce this to a total-fee
increase test. Its estimation, exact inequality, interaction with existing
fee gates, and treatment of timelocks remain design work.

The existing FF-downgrade rule blocks chained replacements while node-FF is
active. Keep that protection during coexistence; clarify its original intent
and test the target policy with node-FF disabled before retirement. Rules still
need coin IDs to validate spends and identify conflicts. The goal is to remove
singleton-specific handling while preserving generic admission protections.

The [Pathway](pathway.md) turns this target into small, testable steps.
