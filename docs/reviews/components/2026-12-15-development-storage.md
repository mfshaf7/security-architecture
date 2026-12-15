# Development workstation storage maintenance

## Summary

This review applies to the operator's local installation and the
[existing approved composition](2026-10-24-configurable-ai-routing.md).
This update supersedes the previous periodic cleanup and Docker policy.
It covers completion of a verified deployment and explicit operator actions.

## Earlier scope

- `platform-engineering@b317d375fae8e8348ddd6a8d7383ef691646ba70` from [Platform review](https://github.com/mfshaf7/platform-engineering/pull/414)
- `platform-engineering-tree@04d7a9766a390be91ec6ec20036e44f451654abf`

## Review Areas

- The user job must run reviewed copies with healthy recovery stores,
  an active composition and exclusive lifecycle, recovery and checkpoint locks.
  Keep unclassified diagnostics, live source, rollback code, all backups,
  private work, recovery keys and application volumes outside deletion.
- The installed root helper owns one fixed local image retirement action.
  It accepts exclusions only. It has no caller-selected removal targets,
  root shell, arbitrary filesystem operations, registry credentials or
  remote writes. It serializes with image integrity recovery. Keep root
  ownership over the helper and its initial pin set. Limit scope to this
  workstation and the admitted image families. User and browser inputs
  cannot expand the helper's eligible set.
- Review current and previous releases, controller references, recent use
  and offline needs before commissioning. Only retire older, unreferenced
  identities after independent registry manifest proof and a fresh local
  check. Registry availability can change. Keep offline dependencies pinned.
- Shared Docker resources remain under the existing engine policy. The
  maintenance service does not touch Docker. Only an explicit job release
  can retire a matching scratch directory. Preserve failed builds, shared
  dependencies and recovery artifacts.
- Both recovery stores must verify an after-deployment checkpoint before
  notification. Release the backup lock first. A deferred or failed service
  leaves the checkpoint valid and requires separate review. Compare the
  checkpoint to the active deployment, lock the existing lifecycle and
  require the approved installed source. Preserve the current and prior
  serving builds and any Git parent build. Unknown or changed content
  stays protected. Duplicate notifications cannot age a build.
- Only an explicit operator action may retire up to six Kubernetes image
  identities. Validate the manifest and configuration against the local
  identity. Recheck references and aliases before removal. Persist the
  attempt, verify absence independently and stop on uncertain outcomes.
  The reviewed pins include previous exclusions. A registry cannot guarantee
  future availability. Keep offline dependencies protected.
- Tests cover clock windows, rollback, prior attempts, identity replacement,
  missing inventory and backup lock release. Check both installed copies,
  the service receipt, the protected image plan and the recovery pair after
  local adoption. Exercise removal only with isolated test resources.

## Reviewed completion sources

- `platform-engineering@8bded25baae2c82a5a6d86bc8e4fbd3a41713751` from [platform-engineering #419](https://github.com/mfshaf7/platform-engineering/pull/419)
- `platform-engineering-tree@d6330792df11b68b1957302e06b275e742183cde`

## Decision

Accept this maintenance revision for the local installation at the
[composition decision](2026-10-24-configurable-ai-routing.md). Keep the old
storage timer disabled. The backup timer remains active. Pause storage
on an incident and preserve the previous approved source pair for rollback.
No provider access, product installation or production rollout changes.
