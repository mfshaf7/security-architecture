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

## Decision

Approved for the exact reviewed local source above. Keep rollback points and
monitor backup age and credential expiry. Disable the scheduler and roll back
the Platform and Security source pair together if required. Preserve the
recovery material. No unattended production rollout is covered.
