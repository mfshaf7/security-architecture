# Local encrypted recovery checkpoints

## Summary

Operator-local backup and restore for the [Console composition](2026-10-24-configurable-ai-routing.md).
The current manual application checkpoint remains protected. No release promotion,
production account or new application API is authorized.

## Scope Delta

- `platform-engineering@3d44a3bc37fe4b45bb2efe9c95c14e3eee8f334d` in [Platform review](https://github.com/mfshaf7/platform-engineering/pull/413)
- `platform-engineering-tree@0c8154e5b830131d5764912dda71034e0580ccc1`

## Review Areas

- Identity and secrets. The timer is scoped to the local operator. It reads
  existing Vault and cluster authority and uses the previously verified
  recovery key through a private file. There is no automatic token issuance
  or added Vault policy. Both local stores carry sensitive material. Only
  the encrypted envelope is portable. Review the operator's access if
  changing installation identity or adding users.
- Runtime. The installed script runs separately from mutable worktrees.
  A host-specific inventory limits volumes. The existing WSL root interop
  reads data for exports. It does not mount another system, perform repairs
  or modify live volumes. Scratch contents are sensitive until removed.
  Loss of this PC still requires separate offline custody.
- Delivery. Git notifications cannot authorize a merge. Upstream checks
  read enrolled default branches. A local notice neither proves acceptance
  nor grants release authority. Notifications can lag external mutations.
  The scheduled worker has no application deployment role.
- Recovery. Only verified, journaled IDs are eligible for rotation after
  integrity checks. Deleting a primary snapshot independently cannot request
  a mirror deletion. Both stores and the encrypted envelope were checked.
  The mirror rebuilt all saved worktrees and the isolated database rehearsal
  passed checksums. These checks do not prove bare-machine recovery.
- AI. No model, data projection, or prompt permissions change.

## Deployment checkpoint follow-up

A repeated completion could displace the mirror rollback point. The latest
verified snapshot from each side now has an independent retention slot.
The timer allows the normal hook two minutes after it first observes a
ready change. A missed hook still leaves a scheduled recovery path. A
disposable pair reproduced the repeated completion and retained both
sides through rotation. The existing access and encryption scope is unchanged.

## Recovery overview and folder layout

The overview uses only local files. It shows selected journal fields and
short snapshot identifiers for the drive holding the page. It does not
load remote assets or expose secrets. Treat the page, history and error logs
as private operator data. Both stores retain the existing identity checks.
A report can be stale or unavailable after disconnection. Check the
timestamp and confirm the store before recovery. The browser, migration
and rollback checks cover the local layout. Machine replacement remains
outside this decision.

## Optional historical storage

The report selects the local recovery tools link when the historical
folder is absent. No archive content, machine paths or credentials are
added to the page. The timer has no new deletion authority. Operator
retirement of historical data is a separate local decision. Verify the
current stores and preserve recovery keys and essential evidence first.
Current manual and automatic recovery points retain existing protection.

## Consolidated volume export

- `platform-engineering@0c93b79d0e059e924e74f14f737fde00d0a84559` from [Platform #418](https://github.com/mfshaf7/platform-engineering/pull/418)
- `platform-engineering-tree@09486c268ac7a4f8a894f69237224360e8633329`

This revision supersedes the earlier checkpoint implementation for the
local installation. All bound roots must match the enrollment before the
existing elevated tar command runs. It receives only the validated root
names under the local volume directory. No shell, new principal, stored
credential or additional directory is authorized. The operator processes
the compressed stream in private temporary storage without extracting
archive paths. That storage holds sensitive data until cleanup.

Enrollment failures, unexpected roots, links, incomplete transfers and
invalid archives block publication. The previous verified pair remains
available. Local tests compared the old and new archive contents and
restored each volume independently. A read-only export verified nine
volumes with one WSL launch. Encryption, independent restore checks and
retention still apply. Verify both installed stores after adoption.
A volume capture can fail as a unit and needs enough private scratch space.

## Reviewed Docker disconnect

- `platform-engineering@ef32edf4ebe724d5bae8ba4d2d6fcb39312451a7` in [Platform #431](https://github.com/mfshaf7/platform-engineering/pull/431)
- `platform-engineering-tree@065aa3a1d89b26a63ab3ef1028c4d791042ce428`

The existing local operator can review the kernel evidence and confirm
that specific recovery. The scheduler cannot make this decision. The
private receipt covers one boot, the exact timestamped fault list and
the recovered devices. A disappearing workspace volume, unrelated
failure or uncertain disk identity still requires investigation.
The operator must independently confirm that the workspace uses a
separate volume and inspect both stores before resuming.

Each backup check requires the same filesystem after journal replay,
the read-only Docker tools image and zero recorded ext4 errors while
the fault remains visible. Unrelated faults, missing evidence and
changes to the reviewed incident stop capture. Storage cleanup cannot
use the decision. The review adds no elevated caller, credential,
recipient or data source. The earlier controls for encrypted stores,
independent restores, verification and retention still apply.

Local tests exercised the original refusal, changed evidence, an
additional fault, a new boot and the independent cleanup check. Both
previous copies of working files and operational data restored before
adoption. Verify fresh snapshots on each store and the next scheduled
run after installation. Withdrawing the local receipt restores the
original stop on historical disk faults. No Console release is approved
by this checkpoint decision.

## Decision

Approved for the reviewed local checkpoint runner at the latest revision above. Keep rollback points and
monitor backup age and credential expiry. Disable the scheduler and roll back
the Platform and Security source pair together if required. Preserve the
recovery material. No unattended production rollout is covered.
