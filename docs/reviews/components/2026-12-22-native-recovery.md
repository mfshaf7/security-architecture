# Local Linux recovery and enrolled backup exports

## Summary

- Existing local activation remains `approved-with-findings`.
- Retain the [previous decision](2026-12-22-scheduled-integrity-ownership.md),
  [repository restrictions](2026-12-21-repository-lifecycle.md) and
  [backup review](2026-12-15-local-recovery-checkpoints.md).

- [Review platform-engineering #434](https://github.com/mfshaf7/platform-engineering/pull/434) for `platform-engineering@4cdb312833a00f3e161c86c59919d6822d085783`

Reviewed Platform tree `platform-engineering-tree@de516821fcd6484ccdaaf87847b475c53aaa06be`.

## Scope Delta

The single-operator installation can request image checks, confirmation,
bounded repair and export of the enrolled volumes through a local system
socket. These operations no longer require a Windows round trip.
Explicit commissioning remains administrative. The reviewed installer,
root-owned files, system manager, cluster inventory and processes running
under the operator UID are inside the trust boundary.

## Review Areas

- Identity and secrets. The socket grants access only to the configured UID.
  The worker independently checks the peer. The caller verifies the listener.
  Any process with this operator identity can invoke the allowed operations
  and read the enrolled data. Do not share the account with untrusted users.
- Runtime. Root receives a fixed operation or a digest. It accepts no shell,
  executable, arbitrary path, general command arguments or image cleanup.
  The image checker retains its lock and permission protocol. The supervisor
  can reconnect before a check or confirmation starts. Repair and uncertain
  results do not retry. Keep the current health separate from older evidence.
- Backup. Root enrollment fixes the list. The worker checks bindings with
  the cluster again, refuses changes and emits a final marker only after
  the archive succeeds. The backup runner checks the stream, separates and
  validates the volumes and retains both encrypted stores. Operational data
  remains sensitive and access must stay limited to this installation.
- AI. No additional provider, project, repository or model authority.
- Delivery. Tests cover service isolation, refused peers, invalid requests,
  changed volume lists, interrupted exports and the authorization boundary.
  Retain the previous approved source pair and a verified checkpoint.

## Decision

Require exact approved revisions and a verified backup before installation.
Check the installed service directly and under the scheduled isolation
settings. Check image confirmation, the scheduled credential receipt,
workload readiness and independent volume reads from both backup stores.
If needed, roll back the Platform and Security pair and reinstall their
recovery tools together. Preserve unresolved incidents.
