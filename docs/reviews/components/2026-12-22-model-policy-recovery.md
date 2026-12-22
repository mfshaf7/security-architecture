# Model policy and request recovery review

## Summary

- Existing local activation remains `approved-with-findings`.
- Keep the [prior Model Operations review](2026-12-22-model-operations.md),
  [repository restrictions](2026-12-21-repository-lifecycle.md) and
  [local backup review](2026-12-15-local-recovery-checkpoints.md) in force.

- [Review platform-engineering #432](https://github.com/mfshaf7/platform-engineering/pull/432) for `platform-engineering@5e33dd0e3a7e38663dbab2a84bfaec725b5f90b0`
- [Review operator-orchestration-service #470](https://github.com/mfshaf7/operator-orchestration-service/pull/470) for `operator-orchestration-service@e23d032abae686c683f030d02b171a85a42bcae2`
- [Review governance-operations-console #235](https://github.com/mfshaf7/governance-operations-console/pull/235) for `governance-operations-console@00afa656e83ac0dbf36a852ff5b0c5fefd0bdd2a`

Reviewed Platform tree `platform-engineering-tree@486f0a19cccf1cff709e0b32a89ccb8521b1ecf7`.

## Scope Delta

The two temporary permission changes were reversed and the resulting Platform
tree matches the earlier reviewed release. The checkpoint repair has its own
review. This release verifies the registered task routes, preserves direct
connection checks and follows a slow request through read-only checks.

## Review Areas

- Identity and secrets. The operator, task, caller, authority and secret
  boundaries remain unchanged. Requests use the original operator session.
  No key or provider output is added to profile metadata.
- Runtime. All active tasks require valid route configuration or the original
  verified direct binding. A valid managed route does not imply inference.
  Direct model integrity and audit storage checks remain in place.
- AI. An ordinary question retains the admitted context and answer-only
  instructions. Draft controls require their existing scope. Input sizing
  uses the transmitted message. The gateway still rejects oversized input.
  An audited attempt for the correct task is required to explain a model
  failure. Policy denial does not grant fallback or trigger a retry.
- Delivery. Lost replies trigger bounded reads. A prior successful result
  cannot confirm a later reversal. Separate approval, exact source receipt,
  original checkout protection and review still apply to rollback. The
  application history is distinct from the latest verified result.

## Decision

Retain the existing worker and installation boundaries. Require matching
merged revisions and the previous deployment checkpoint before activation.
Use the [walkthrough](https://github.com/mfshaf7/governance-operations-console/blob/main/docs/product/walkthrough-inventory.md#model-operations)
for installed evidence. Restore the previous reviewed set if activation
fails. Separate experimental account testing remains open for future release.
