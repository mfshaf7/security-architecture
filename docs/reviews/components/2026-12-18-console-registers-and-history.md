# Console registers and history

## Summary

Approve the linked Console, workflow broker, governance contract and
control fabric changes for the existing local dev-integration installation.
The [composition decision](2026-10-24-configurable-ai-routing.md) binds
the reviewed source revisions and the published worker image.

## Scope Delta

The register and history views use bounded reads. Governance Activity
supports filtering by time, narrowing the event stream, continuation and
inspection of one event. Proposal and Delivery query linked status and
report incomplete coverage. The Console keeps the user's position during
refresh and offers recovery at the failed section. Repository custody
maintains a derived lookup in its existing private storage.

## Review Areas

- Identity and secrets. Existing caller and session checks still apply
  to the list, selected event and conditional reads. Reuse depends on
  the authorized scope and source revision. Keep private records,
  credentials, runtime captures and the review gallery outside public
  source. Reject denied reads even when a previous response is available.
- Delivery. The OpenProject reads use existing project and type boundaries.
  Unconfirmed status can affect filtered totals. Withhold those results
  if coverage is insufficient. Do not infer completion from missing data
  or treat an unavailable source as an empty register. No new write,
  approval, authoritative record or workflow transition is authorized.
- Runtime. The broker retains the underlying records when its private
  index is stale. Each activity read is bounded and continuation preserves
  ordering. PostgreSQL migration 0017 adds 17 indexes. Building them
  needs disk and can temporarily delay writers. Take a paired checkpoint
  before activation and check migration, reads and the worker afterwards.
  The worker comes from [build 50185354075](https://github.com/mfshaf7/workspace-governance-control-fabric/actions/runs/50185354075).
- AI. The change grants no new model access, tools, context or inference
  actions. A visible record does not grant permission to send it to AI.
- Evidence. Owner checks covered caller denial, source coverage, paging,
  selected detail and retry. A disposable PostgreSQL rehearsal preserved
  10,000 synthetic events through upgrade, downgrade and upgrade. Local
  packaged browser checks passed for 18 cases. The production dependency
  audit passed after a lockfile update. Recheck the running installation
  after activation. These checks establish no live performance target.

## Reviewed sources

- `workspace-governance@6a63fa80bf0498d21ad1cfd2e5bca10cf851ac51` from [workspace-governance #333](https://github.com/mfshaf7/workspace-governance/pull/333)
- `workspace-governance-control-fabric@85bb66aaeeb3b33c4de957f1d0119b045789f50b` from [workspace-governance-control-fabric #129](https://github.com/mfshaf7/workspace-governance-control-fabric/pull/129)
- `operator-orchestration-service@eb71bcb168b1fa3964d5ca65decfd37086d91857` from [operator-orchestration-service #463](https://github.com/mfshaf7/operator-orchestration-service/pull/463)
- `governance-operations-console@c73903b7c334c63bf7316c2e04edac316ec605cd` from [governance-operations-console #225](https://github.com/mfshaf7/governance-operations-console/pull/225)

## Decision

Approved for dev-integration only at the exact paired revisions above.
If a supported read loses authorization, coverage or ordering, restore
the previous reviewed composition and worker together. Preserve source
records. Reverse the additive indexes only through the tested migration
procedure if necessary. Verify the restored release and its checkpoints.
