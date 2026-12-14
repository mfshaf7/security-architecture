# Local startup and Delivery refresh

## Summary

This delta review covers the local Dev Integration
[accepted composition](2026-10-24-configurable-ai-routing.md).

## Scope Delta

- `platform-engineering@813a5533083af0b1b8d1121c0cf6824138846d8b` from [PR 408](https://github.com/mfshaf7/platform-engineering/pull/408)
- `platform-engineering-tree@349c5496b25b34097aeb1fcf98a496cf66011b60`
- `operator-orchestration-service@93784da9fe9087e589b0498abfcd04dcecf2d950` from [PR 460](https://github.com/mfshaf7/operator-orchestration-service/pull/460)

## Review Areas

- Identity and secrets. Each workflow checks its own admitted profile and
  identity. Cluster verification is shared only within one group read.
  Confirmation checks live Secret versions after rotation and after probes.
  Missing, changed and unconsumed credentials still fail. All four native
  ownership and consumption tests passed, including wrong revision denial.
- Runtime and delivery. The optional activity worker starts after Temporal.
  Local release reuse checks pinned inputs, deployed release and live named
  resources. An incomplete proof follows the upgrade path. The Go heap target
  is advisory. Neither artifact verification nor provider checks are bypassed.
  The complete runtime starts the tunnels after owner startup and publishes
  the prepared API settings together. No added cluster role, public endpoint,
  new credential issuer or production action is admitted.
- Data and AI. The existing OpenProject administrator adapter runs fixed,
  read-only queries inside the web container under a bounded transaction.
  Only a digest leaves the container. No row, database credential or Secret
  content is emitted. Unknown results cannot authorize a skipped full repair.
  Health reads use exact names in the original namespaces. AI permissions,
  projects and storage boundaries remain unchanged.

## Decision

Approved for this exact local composition. Verify effective source, workload
readiness, timer evidence, deployment reuse and the Delivery loop on activation.
Restore the preceding reviewed source set together for rollback. This review
authorizes no changes to shared production services.
