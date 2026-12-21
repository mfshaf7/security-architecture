# Repository Control release assessment

## Summary

- decision: `approved-with-findings`

The [source review](2026-12-21-repository-lifecycle.md) permits a reversible
archive test on one selected repository. This review binds that scope to
the following local installation. It covers Repository Control changes
and waiting feedback in Proposal. It grants no customer or production access.

- [Review workspace-governance #334](https://github.com/mfshaf7/workspace-governance/pull/334) for `workspace-governance@2fc365da3cd8249a88dc014a75cfb3358e4a5b19`
- [Review workspace-governance-control-fabric #130](https://github.com/mfshaf7/workspace-governance-control-fabric/pull/130) for `workspace-governance-control-fabric@6c5226a540f34643ed9d4523f99d2a44952b8a93`
- [Review operator-orchestration-service #467](https://github.com/mfshaf7/operator-orchestration-service/pull/467) for `operator-orchestration-service@5d083705f1a5300fe9e4ae756ee36a2efd977b6b`
- [Review governance-operations-console #230](https://github.com/mfshaf7/governance-operations-console/pull/230) for `governance-operations-console@e84312621f37b8fff1cccf620bead1b614fb0cbc`
- [Review platform-engineering #422](https://github.com/mfshaf7/platform-engineering/pull/422) for `platform-engineering@a070ce8dff78af250864ce7d2cc8208ca17f5eb6`

Platform tree `1c08683105c64ba6ca0712c6fe7716e310f6fde4`. Image evidence from [workspace-governance-control-fabric build 50763210692](https://github.com/mfshaf7/workspace-governance-control-fabric/actions/runs/50763210692) and [operator-orchestration-service build 50763307756](https://github.com/mfshaf7/operator-orchestration-service/actions/runs/50763307756).
The approved control fabric worker is `ghcr.io/mfshaf7/workspace-governance-control-fabric-worker@sha256:7358735af79cd0d4ae0da717072d2d61654a03ea36ce5ab5c820571130df9cfc`.

## Scope Delta

The register reuses verified list fields while checking current registration.
History remains independently readable. The operator reviews the impact,
approves the exact action and uses the archive receipt for reversal. The
Platform checks both manifests and the exact release before enabling writes.

## Review Areas

- Identity. The authenticated Console and current registration control the
  review. A different repository, renamed account, stale input or unknown
  action cannot inherit approval. Registered dependencies may be incomplete.
- Secrets. A dedicated selected-repository organization installation supplies
  time-limited credentials through the existing renewal path. Keep keys,
  grants and private records out of source, diagnostics and model context.
- Delivery. Reviewed source checks, status checks, both service image builds
  and desktop exercises. The Console checks included 25 browser cases and
  1,293 tests. The service passed 2,256 tests. The isolated control fabric
  suite covered 615 tests with 14 skipped. No external write is inferred.
- Runtime. Separate status and history from changes. Recheck the provider
  version and impact before applying the request. Preserve original receipts,
  interrupted requests and the last accepted source set across rollback.
- AI. No new model permission, data transfer or approval path.

## Decision

Proceed with the local installation. Two findings remain subject to the
[operating conditions](2026-12-21-repository-lifecycle.md). Verify renewal,
the selected identity, archive and linked restore, both receipts and final
writability. Stop and reconcile unexpected state before retrying. Continue
to require operator review for dependencies outside recorded relationships.
Additional targets, unattended actions, deletion and transfers are excluded.
