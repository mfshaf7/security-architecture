# Development workstation storage maintenance

## Summary

This review applies to the operator's local installation and the
[existing approved composition](2026-10-24-configurable-ai-routing.md).
It covers the separate opt-in maintenance timer and operator runbook.

## Scope Delta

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
- Docker action is limited to old default builder cache. Never apply it
  against a remote engine. Keep failed builds for diagnosis. Release
  only disposable scratch after preservation of evidence. Protect unknown
  directories and suspected corruption. Review journal failures locally.
- Local checks include candidate exclusions, unavailable references,
  retention, source custody, shared validation and binding readback.
  Confirm native runtime, recovery copies, pins and timer after installation.

## Decision

Approved for this exact local maintenance scope. No changes to provider
identity, user approval, managed cluster rollout or packaged product scope.
Pause the timer on an incident. Preserve the prior source pair for rollback.
