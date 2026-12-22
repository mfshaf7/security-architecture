# Scheduled integrity verification under service isolation

## Summary

- Existing local activation remains `approved-with-findings`.
- Keep the [previous decision](2026-12-22-model-policy-recovery.md),
  [repository restrictions](2026-12-21-repository-lifecycle.md) and
  [local backup review](2026-12-15-local-recovery-checkpoints.md) in force.

- [Review platform-engineering #433](https://github.com/mfshaf7/platform-engineering/pull/433) for `platform-engineering@99c26569f16ff5969767c74d60f6dc61f188ef25`

Reviewed Platform tree `platform-engineering-tree@bf5a1162598686d27fd029b89d6ac7a54454b1c5`.

## Scope Delta

The scheduled credential service can encounter a temporary readiness fault.
Its user namespace hides root ownership. The previous preflight treated an
unmapped account as an unsafe installation and blocked a later startup.
The change checks ownership through the existing user manager, retaining
private temporary storage and the restriction on new privileges.

## Review Areas

- Identity and secrets. The caller remains the same unprivileged user. The
  fixed metadata query has no shell, operator input, secret or model payload.
  It cannot run the privileged helper. The user manager and its host view are
  part of the existing trusted local installation.
- Runtime. The query is limited to a single-user mapping, three fixed paths
  and bounded execution. Each result must match root ownership and the same
  device, inode and mode in order. Missing proof, unsafe modes, links, stale
  bytes or a failed manager stop launch. The checker independently validates
  the installation before any image operation.
- AI. No model permission, provider route, context or action scope changes.
- Delivery. Direct and isolated observations matched for the installation.
  A user-owned copy failed before launch. Scheduled recovery tests exercise
  transient readiness, repeated observations, malformed evidence and denial.
  The worker, root helper, recovery journal and image policy remain unchanged.

## Decision

Require a verified recovery checkpoint and matching source revisions before
activation. Verify the installed service under isolation and check the next
credential receipt and readiness. Roll back the Platform and Security pair
together if needed. Preserve unresolved incidents for inspection.
