# Broker project instance control source review

## Summary

The scoped Broker API exposes admitted instance pages, selected operation
logs and confirmed Reset readback to the existing Prototype and Delivery
source surfaces. The release still requires exact composition review.

## Scope Delta

[Broker PR #448](https://github.com/mfshaf7/operator-orchestration-service/pull/448)
at `9a24a2a0b325a05af86230f101dae4edc2b59702` merged as
`25f9d7176745cb20c0d7e8ae84e63c3d8d0e6999` and consumes
[Platform PR #399](https://github.com/mfshaf7/platform-engineering/pull/399)
at merge `67f44dad57e63fb181413803d2f6305c405d0561`. The
[Delivery runtime custody review](2026-11-29-delivery-project-runtime-custody.md)
records the underlying project admission and compatible source handoff.

## Review Areas

- Identity and delivery. The Broker validates the caller and bound operator
  and derives installation and project custody from the admitted source
  session. Every visible page row requires authorized project access.
  Completed Delivery sessions can read original outcomes and have read-only
  access. The Broker derives the original control operation ID and checks
  both identifiers and scope on Platform readback.
- Secrets and runtime. The transport uses the existing server-held Platform
  caller credential. Selected logs are bounded and served without caching
  or canonical source projection. The log route cannot choose a provider,
  workload, file or host path. Reset requires the exact stopped instance
  revision and the confirmed retained volume revision. Platform owns the
  effect and records its outcome. When the first reply is lost, a pending
  observation lacks reset proof. An explicit replay can resume the same
  volume-bound operation.
- Evidence. The targeted HTTP cases and disposable K3s rehearsal exercised
  paged instances, selected and unavailable logs, foreign operator denial,
  refusal of stale or absent confirmation, recovery of the original Reset,
  and Resume with the same qualified build and fresh project data. The
  rehearsal used the protected Platform provider and the actual Broker HTTP
  handler. It removed the disposable namespace.

## Decision

`approved` for source landing of the exact Broker head above through the
approved Work Session. Retain the existing deployment and operating gates for
the final Platform, Broker and Console composition. The previous
[Delivery maintenance review](2026-11-29-console-delivery-workflow-maintenance.md)
continues to cover its separate implementation changes.
