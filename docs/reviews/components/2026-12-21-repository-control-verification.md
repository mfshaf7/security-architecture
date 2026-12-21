# Repository Control startup and walkthrough review

## Summary

- decision: `approved-with-findings`

The [earlier release assessment](2026-12-21-repository-control-release.md)
and [source restrictions](2026-12-21-repository-lifecycle.md) continue
to apply to this local installation.

- [Review governance-operations-console #231](https://github.com/mfshaf7/governance-operations-console/pull/231) for `governance-operations-console@f86c5dfb6a9a10bd3d097cd00a82757da8857fee`
- [Review platform-engineering #423](https://github.com/mfshaf7/platform-engineering/pull/423) for `platform-engineering@f29c404b40897b62b9987e4cf796b517462a3a15`

Platform tree `6e081099d09444b26a74e3d3e8be8b1b7b4f7c05`.

## Scope Delta

Platform sets the approved history mode before first startup. The workflow
service creates the journal on its existing mount. The final check verifies
the journal independently. A read-only installation still needs its existing
records to show history. The Console change records walkthrough evidence.

## Review Areas

- Identity and secrets. The existing authorization checks, selected installation,
  dedicated credential and immutable repository identity remain mandatory.
- Delivery and runtime. The startup test reproduced the mismatch on the
  previous version. Check empty and existing storage, disabled access and
  unsafe directory links. Both release decisions use the same revisions and tree.
- Data protection. Keep private records and the original receipt chain on the
  retained volume. No personal account, general administration or extra
  repository grant is approved.

## Decision

Allow the existing local scope only, subject to the two outstanding conditions
in the source review. Check the installed services, renewal and history again.
Roll back the reviewed sources and approval together while preserving the
journal and reconciling any outstanding request before another operation.
