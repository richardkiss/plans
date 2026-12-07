**[agent draft — I haven't reviewed this text yet]**

# Decisions and open questions

## Direction

- Move singleton tracking, rebasing, and composition to permissionless resolvers.
- Keep the full node's conflicting-spend relay generic and resource-bounded.
- Keep the rebase and eligibility primitives in `chia_rs` available to resolvers.
- Establish a working recovery path before retiring node fast-forward.
- Target throughput through resolver-built compositions. Measure confirmation
  delay too, so the transition's effect on existing users is visible.

Contract deployers are plausible resolver operators because they benefit from
throughput. Operational coverage still needs to be demonstrated.

## Decisions needed at each step

| Step | Decision or evidence needed |
|---|---|
| Live observer | Inputs, verified continuation identity, cold-start recovery, restart and reorg behavior |
| Active rebase | Retry policy and protection against duplicate execution |
| Local annex | Recent-spend window, validation rules, replay handling, per-coin and global limits |
| Annex relay | Message flow, interoperability, request limits and amplification bounds |
| Replacement and composition | FF-downgrade intent, fee/cost rule, timelock policy, pinning and replay tests |
| Rollout | Coverage and failure criteria, mixed-version behavior, resolver outages, rollback procedure |
| Cleanup | Remaining lineage-query and index consumers, external library consumers |

The open policy question is how the downgrade protection should interact
with the optional fast-forward switch proposed in
[#21284](https://github.com/Chia-Network/chia-blockchain/pull/21284).
Observation and local annex work can proceed independently.

The [Pathway](pathway.md) gives the order and completion checks. The
[Evidence](evidence.md) records the original audit and its constraints.
