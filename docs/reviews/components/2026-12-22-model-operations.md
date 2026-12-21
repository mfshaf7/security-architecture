# Model Operations release review

## Summary

- Decision for the existing local installation is `approved-with-findings`.
- The [previous review](2026-12-21-test-evidence-context.md) and
  [repository restrictions](2026-12-21-repository-lifecycle.md) remain in force.

- [Review platform-engineering #426](https://github.com/mfshaf7/platform-engineering/pull/426) for `platform-engineering@5592aef90fafb9f1042214e99f3fe21b814f1b2b`
- [Review operator-orchestration-service #469](https://github.com/mfshaf7/operator-orchestration-service/pull/469) for `operator-orchestration-service@2c93ead00e2ef604e2ed34910d102cdd7400228f`
- [Review governance-operations-console #233](https://github.com/mfshaf7/governance-operations-console/pull/233) for `governance-operations-console@3c57f4dece8480632ccbc6e99107b13707adf24f`

Reviewed Platform tree `platform-engineering-tree@383ea0c3492593a0ddb3108599d7c9803cfb9a46`.

## Scope Delta

Readers may share a connection snapshot. Writers still exclude all readers.
The service can return a summary page for the signed-in operator. Original
operation data remains private. The Console separates editing, review,
implementation and verification. A compatible task group can supply one
request template without designating a task for execution.

## Review Areas

- Identity and secrets. Caller and operator scope remain mandatory. The
  service rejects a cursor from another scope or revision. A denied read
  removes protected details and unsent key material. Retry checks state
  without replaying a write. Provider keys stay with Platform and Vault.
- Runtime. List and detail share a verified revision. A corrupt file or
  a repeated change during the read stops the request. Writes still load
  the file under the transaction lock. Full responses remain available to
  existing clients. Shared reader tests also checked rejected writes and
  unchanged records. Cost on a cold read still grows with the journal.
- AI. Preparing a task group requires admission for each task and a common
  reviewed owner, format and digest. Tests covered a missing grant and
  mismatched outputs. The proposal grants no invocation, provider,
  approval, or activation rights. Security acceptance remains separate.
- Delivery. The default history response and stored format are unchanged.
  Owner checks cover both service images. Isolated browser tests cover
  changed settings, expiry, a pending response after access loss and
  recovering an original command. The operator accepted the dialog layout.
  The rehearsal used simulated providers for routing and restoration.

## Decision

Retain local scope and the previous restrictions. The
[Console walkthrough](https://github.com/mfshaf7/governance-operations-console/blob/main/docs/product/walkthrough-inventory.md#model-operations)
tracks installed verification, recovery and real provider checks. Keep
unqualified connections experimental. Verify all source revisions, the
existing worker digest, account boundaries and startup before relying on
the result. If verification fails, restore the last matched release and
its decision. Do not replay writes or transfer credentials between accounts.
