**[agent draft — I haven't reviewed this text yet]**

# Pathway

The goal is a full node that handles ordinary spends and relays bounded
conflicting traffic, while permissionless resolvers handle singleton tracking,
rebasing, and composition. The `chia_rs` rebase tools stay available to resolvers.
This is mempool policy work; it needs no consensus fork.

Each step below has a concrete result and a check before moving on. The labels
in parentheses connect to the older design notes. They are references, not a
fixed number of PRs.

## 1. Record what the historical prototype established (R1)

**Done for historical data.** A read-only prototype scanned one million mainnet
blocks and sampled singleton-shaped spends. It found eligible spends and
measured lineage depth and indexed lookup time. The weighted estimate is roughly
48,000 eligible spends in that window, with the sampling limits described in
[Measurements](measurements.md).

This establishes a workload to investigate. It does not measure live stale
submissions, actual node rebasing, or resolver coverage. Keep the prototype and
results as a baseline; its indexed cold-start walk is an experiment, not the
required architecture for the resolver.

## 2. Follow live singleton movement without submitting anything

The live observer has a local prototype with replay tests. A repeatable
live run on a synced node is pending. Use it to observe mempool bundles
and confirmed blocks. Follow successors as blocks arrive, persist the
tracked state, and handle reorgs.
Validate the singleton's identity and continuation; choosing the first child
with the same puzzle hash is insufficient when several children match.
Cold-start recovery must work on fresh node databases, which no longer create
`coin_parent_index`; choose a resolver-owned index or another bounded recovery
method.

Record stale arrivals, observed rebases, missed successors, and recovery time.
Separate what the observer can see from network-wide estimates. Attribute the
existing eligible examples to puzzle types as a small supporting task.

**Done when:** a repeatable local run follows real eligible lineages, recovers
after restart and a simulated reorg, and reports its observation gaps.

## 3. Rebase and resubmit one pending bundle (R2)

Use the existing `chia_rs` primitives to move a stale singleton spend to its
verified current tip, retaining the original signature and companion spends.
Start on a controlled network; then run a limited live experiment.

Test both a node holding the original bundle and a node that has dropped it.
A rebased bundle can conflict through its companion spends on the former;
acceptance and confirmation must be measured, not assumed for every bundle.
Check that repeated observations and retries preserve the user's intended
number of executions.

**Done when:** an end-to-end test confirms a rebased bundle, retries are bounded,
and restart/reorg tests preserve the pending work. This step proves rebasing;
composition comes later.

## 4. Specify and test a bounded local annex (N1a)

Start from `ConflictTxCache`. Write admission rules for bundles whose removals
are unspent or were spent within a recent window. Specify validation, replay
handling, per-coin limits, total cost and memory limits, expiry, and reorg
behavior. Choose parameters through tests. Align the history requirement with
the lean coin store's retained history.

Declared fees can rank conflicting bundles, but they are not paid merely by
entering the annex. Signature construction alone is not an adequate spam budget.
Measure the work spent rejecting invalid and duplicate bundles too.

**Done when:** local tests cover stale valid bundles, invalid bundles, duplicate
rebases, overflow, expiry, and reorgs, with explicit resource bounds. Keep this
change local before adding relay.

## 5. Relay annex bundles between nodes (N1b)

Prototype announce, fetch, and serving from the annex. Existing transaction
messages are a candidate; confirm their behavior against the current code and
mixed versions before choosing them. Review request limits, repeated
announcements, invalid traffic, and bandwidth amplification.

**Done when:** a multi-node test delivers a born-stale bundle to a resolver,
which rebases it into a confirmable transaction. Demonstrate resource bounds
and old-node interoperability. This provides the permissionless discovery path.

## 6. Test composition and settle replacement policy (P1)

Before changing replacement rules, clarify the intended interaction
between the existing fast-forward downgrade protection and the optional
switch proposed in
[#21284](https://github.com/Chia-Network/chia-blockchain/pull/21284).
Live observation, rebasing, and annex work can proceed independently.

Build concrete replacement tests: an added low-fee spend, a full block, a
companion timelock, a duplicate intent, and an attempted pin. Use them to settle
the fee/cost rule and the timelock rules. The formula in
[Target design](target.md) is a candidate, not an implementation specification.
Keep the FF-downgrade protection while node-FF remains enabled.

Test resolver composition on a controlled network with node-FF disabled and
the annex enabled. This avoids requiring chained replacements to pass the
very FF-specific rule we intend to retire. Check partial confirmation,
recomposition, competing resolvers, and reorgs.

**Done when:** the policy has reviewed examples and tests, and a resolver can
confirm multiple intended singleton transitions in one block under the target
policy. Split implementation into independently reviewable changes.

## 7. Run resolvers with node-FF disabled before changing the default (N2/N3a)

Use an opt-out switch for the trial. Draft #21284 is a possible starting point;
it is not a deployed GFF transition. Keep the annex and resolver available
throughout the test, and retain the ability to re-enable node-FF.

Choose rollout criteria before the trial: observed traffic covered, stale-work
recovery, confirmation delay, failures, and behavior when a resolver is down.
Test mixed versions and sparse resolver coverage. The historical R1 estimate
cannot establish this coverage.

**Done when:** measured operation supports disabling node-FF by default without
losing the recovery path. Resolver availability is an operational gate, not just
a published reference implementation. Enable composition where the deployed
replacement policy permits it; coexistence with older nodes still needs testing.

## 8. Remove unused node machinery and the lineage query (N3b/N3c)

After the rollout gate, remove node-side rebasing, lineage refresh, FF indexing,
and the obsolete FF-specific replacement and admission branches. Preserve their
relevant replay and pinning protections in the new design's tests.

Then remove `get_unspent_lineage_info_for_puzzle_hash` and its dedicated index.
Audit other users before changing the `spent_index = -1` convention. Coordinate
this step with the lean coin store work.

Keep `fast_forward_singleton`, eligibility detection, and their tests and tools
in `chia_rs` for resolvers (N4). Audit external consumers before any optional
library cleanup.

**Done when:** the full node has no singleton-specific mempool behavior, the
resolver/annex tests still pass, and the mempool no longer needs the singleton
lineage query. Plan index recreation if a rollback needs the old lookup.

## Next small step

Step 2 is to validate the read-only observer on a synced node. Record
which traffic it can see, validate lineage tracking and recovery, and
establish a baseline before trying active submissions.
