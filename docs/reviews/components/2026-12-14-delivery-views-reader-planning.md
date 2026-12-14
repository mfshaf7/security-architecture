# Delivery view synchronization, reader renewal and planning results

## Summary

This review covers local Dev Integration maintenance of the
[accepted composition](2026-10-24-configurable-ai-routing.md). It retains the
previous project, runtime, provider and operator boundaries.

## Scope Delta

- `context-governance-gateway@78e26251a826d5dd65090946ae52afa60173260d` from [PR 37](https://github.com/mfshaf7/context-governance-gateway/pull/37)
- `platform-engineering@c7e77f684b8c8e02c0caa78bdc9080794ba627d6` from [PR 406](https://github.com/mfshaf7/platform-engineering/pull/406)
- `platform-engineering-tree@7010705ef0253d6ce12b4c89f841d51a93d17df8`

Both merged trees match their reviewed source. No Console, Broker, platform
permission, deployment target or credential grant changed.

## Review Areas

- Delivery and runtime. The existing administrator path locks the project
  and updates generated boards and linked public queries together. Duplicate,
  private and unrecognized columns fail closed. Reconciliation no longer
  deletes saved lists by prefix. An isolated OpenProject restore confirmed
  no writes to unchanged views, stable IDs, rollback on a rejected change,
  preservation of private and standalone lists, PI removal and creation
  without a starter list. Historical lists remain outside cleanup scope.
- Identity and secrets. The version-checked patch is read from standard
  input. The existing metadata-only installation selection, resource version
  guard, delivery field and consumer checks are unchanged. A local kubectl
  test and scoped delivery readback confirmed the input path. Agent source
  validation applies committed schema and lineage checks offline. It has
  no issuance authority. Actual issuance retains the two live provider
  checks. Explicit legacy copies still require their exact digest. Tests
  cover promoted, dirty, malformed and untrusted inputs.
- AI and data custody. Work Design and Refinement result budgets now match
  their existing 32,000-token admission limits. Other projections keep
  their own budgets. Boundary and regression tests passed. No additional
  data is admitted, no prompt is replayed and no action is authorized.

## Decision

Approved for the exact local composition above. Confirm the active binding,
consumed reader credential and unchanged Delivery views across refreshes.
Retain the preceding accepted source set for rollback. An older runner can
resume generating redundant lists. This review does not authorize historical
cleanup or extend production or release authority.
