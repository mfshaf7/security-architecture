# Console login sequencing

## Summary

This delta covers local operator login for the
[accepted composition](2026-10-24-configurable-ai-routing.md).
The previous login pulled disabled backend connections into the frontend
transaction. A delayed Docker command left time for an early renewal to
start another integrity scan before the supervisor retried.

## Scope Delta

- `platform-engineering@0524f23124cca06478eaf092589e0a0fc77db120` from [PR 409](https://github.com/mfshaf7/platform-engineering/pull/409)
- `platform-engineering-tree@4259bafe7505f8667699b7b532adc08c06fc7032`

## Review Areas

- Identity and secrets. Scheduled renewal checks the current boot and decision
  before routine maintenance. The existing operating lock, private environment
  files, forced renewal checks and explicit recovery recheck remain in force.
  Delayed startup can delay renewal. The supervisor renews during activation
  and checks the actual consumers before declaring the core online.
- Runtime and delivery. The supervisor waits for the controlled Docker path,
  daemon and Kubernetes readiness within one deadline. It checks the private
  gateway before starting the provider and rechecks that address before
  publishing bindings. Standalone and supervised login paths have separate
  tests. Individual failure recovery remains active. The file integrity
  verifier, recovery authority and image policy are unchanged.
- Host and AI. The workstation ceiling is operator-local. No new host action,
  external listener, model authority or credential issuer is introduced.
  Provider health probes still depend on the successful core marker.

## Decision

Approved for this exact local composition. Qualification requires activation,
current credentials, observation and connection readback. Confirm cold-start
ordering and Windows headroom separately on a real login. Return to the
previous reviewed Platform and Security revisions together for rollback.
No production deployment is in scope.
