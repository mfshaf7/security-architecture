# Work session cleanup and historical readback

## Summary

Review of the local broker and Console changes for interrupted
cleanup and inspection of completed work. Existing
[Console](2026-12-14-primary-console-attention.md) and
[broker](2026-12-14-local-startup-and-delivery-refresh.md) controls remain
in force.

## Scope Delta

The broker keeps the original work session, merged review and caller checks.
The executor records the removal attempt before acting on an owned resource.
Delivery, Prototype and owner bootstrap share the Git checks. The Console
reads completed sessions without deriving an action target from their order.

## Review Areas

- Identity and secrets. Active sessions still require their bound caller
  and operator. The broker links credential state to a specific session and
  intent only. Multiple history entries convey no authorization, credentials,
  private paths or extra Git capabilities. Cleanup cannot establish revocation.
- Delivery. Work completion, Git cleanup and access closure remain distinct.
  Only the exact publication receipt can establish creation of a remote ref.
  Mismatched, dirty, ignored, locked and uncertain resources stay protected.
  Git checks the expected commit on local and remote branch deletion.
- Runtime. Attempt files use exclusive creation, owner-only permissions
  and synchronization of the file and parent directory before removal.
  A previous attempt plus a present resource blocks another removal.
  Restore these records alongside session evidence. Reconcile the current
  state before retrying after restoring an older backup. A backup taken
  before an attempt cannot establish what happened after its capture.
- AI. The change grants no model new access, tools or scope. Publication
  and operator review remain separate.
- Verification. Isolated Git tests cover interrupted close, recreated names
  and changed heads. Browser tests use intercepted APIs. Historical replay
  reads saved records without attempting cleanup. The protected caller
  mismatch cases remain unchanged on the running service.

## Test and audit scope

Test teardown records identity for each synchronous and asynchronous
temporary directory created by the fixtures and preserves replacements.
An isolated full run left no test directories. The documentation audit
reads tracked files and visible drafts. It skips ignored copies and
external links. Required ownership documents remain separately checked.
This audit grants no authority to discard work or evidence.

## Reviewed completion sources

- `governance-operations-console@96132c48b8d7f2a1d0ccca6f43bba4c2b2b9ea96` from [governance-operations-console #223](https://github.com/mfshaf7/governance-operations-console/pull/223)
- `operator-orchestration-service@9700e221ee8c1a046741c35e159ff7cc7683f3e2` from [operator-orchestration-service #461](https://github.com/mfshaf7/operator-orchestration-service/pull/461)
- `workspace-governance@7b89adc05662cde23dc748a0f79729bbd03954ca` from [workspace-governance #331](https://github.com/mfshaf7/workspace-governance/pull/331)

## Decision

Accept for the local installation at the source revisions in the
[composition decision](2026-10-24-configurable-ai-routing.md). Validate
the release with an isolated owned work session and read-only live history
checks. Preserve denials and unresolved earlier records. Keep the compatible
reader in place when rolling back the broker. Suspend affected cleanup
during rollback to an executor that cannot check prior attempts.
