# Local encrypted recovery checkpoints

## Summary

Operator-local backup and restore for the [Console composition](2026-10-24-configurable-ai-routing.md).
The existing manual rollback images remain protected. No release promotion,
production account or new application API is authorized.

## Scope Delta

- `platform-engineering@59c6a2a3f68b7f3e71602d5ef1bfd4e42a9c978e` in [Platform review](https://github.com/mfshaf7/platform-engineering/pull/410)
- `platform-engineering-tree@cce6f003f8042bf8be1a4eb1578a1f3ae8a0443d`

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

## Decision

Approved for the exact reviewed local source above. Keep rollback points and
monitor backup age and credential expiry. Disable the scheduler and roll back
the Platform and Security source pair together if required. Preserve the
recovery material. No unattended production rollout is covered.
