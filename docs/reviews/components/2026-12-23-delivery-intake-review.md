# Delivery Intake decisions in the local Console

## Summary

The single-operator installation remains `approved-with-findings`.
Retain the [model routing restrictions](2026-12-22-registered-model-routing.md),
[local recovery restrictions](2026-12-22-native-recovery.md) and
[repository restrictions](2026-12-21-repository-lifecycle.md).

- [Review platform-engineering #436](https://github.com/mfshaf7/platform-engineering/pull/436) for `platform-engineering@37142e60afaf57a302f8c28d3baab33e783fcd66`
- [Review operator-orchestration-service #472](https://github.com/mfshaf7/operator-orchestration-service/pull/472) for `operator-orchestration-service@c7f21ce8533e2238b8ffff71c0fad5b24a6aa6a2`
- [Review governance-operations-console #237](https://github.com/mfshaf7/governance-operations-console/pull/237) for `governance-operations-console@0910593893072901f668c12c4483217a1a7c1c3e`
- [Review workspace-governance #336](https://github.com/mfshaf7/workspace-governance/pull/336) for `workspace-governance@782bbedee1acaba9c5643313811dab613b123e52` (four review records only)

Reviewed Platform tree `platform-engineering-tree@2773f4fd85ed0d74ee4f47ccfaf9b37a058c6fa7`.

## Scope Delta

A handoff submits a request. An authorized operator must accept it before
the service can apply work. Decline and withdrawal leave the target alone.
Historical links remain distinct from evidence of acceptance. The Console
uses the same confirmation controls for related operator actions.

## Review Areas

- Identity and secrets. Keep existing authenticated service callers and
  operator bindings. Check session expiry before a write. Only the sender
  can withdraw. This installation permits one person to send and review.
  It provides neither separation of duties nor tenant isolation.
- Delivery. Revalidate the source before applying, serialize by source and
  reconcile an interrupted acceptance against target receipts. Retry the
  original decision. The request ID alone cannot attest an Epic.
- Runtime. Restrict the private database to the service user. Do not expose
  commands in list responses, logs or public records. Terminal decisions
  release the saved command. The checkpoint runner snapshots committed
  records separately from the target system.
- AI. No new model permission, automated decision or provider access.
  Advice confers no authority to submit, approve or withdraw.

## Verification And Rollback

Use the owner contract, recovery and browser checks plus a separate
installed verification. Pause submissions during the switch. On rollback,
retain the private database and compatible backup, reconcile outstanding
requests and restore the previously reviewed service and Console together.
Do not infer an atomic restore across OpenProject and the request store.
