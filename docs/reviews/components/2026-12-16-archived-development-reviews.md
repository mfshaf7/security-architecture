# Archived development review detail

## Summary

Extend the [work session review](2026-12-15-work-session-cleanup-and-history.md)
for the Console and broker. Archived review detail remains distinct from
failed reads, usable evidence and an active session.

## Scope Delta

The internal closed review reader in dev-integration recognizes the
original four-field v3 handoff shape on immutable development plans. The
Console consumes optional counts. The existing review, readiness and
mutation contracts stay strict. No new endpoint, storage or entitlement.

## Review Areas

- Identity and secrets. The existing caller and session checks apply.
  The detail classification needs matching review, operator, work item,
  delivery, exact plan and receipt. It exposes no new references or data
  from the rejected plan.
- Delivery. Current validation still rejects the unsupported plan. The
  history reader checks the exact missing fields, digests, scope, receipt
  binding and remaining review references. It does not certify archived
  work, authorize cleanup, substitute a review or edit stored evidence.
- Runtime. The fallback is restricted to the pre-release development
  interval. An unknown format, invalid binding or failed read must remain
  visible. Archive counts do not establish that every session passed its
  checks. The Console keeps history read-only.
- AI. No new access, model invocation, authority or tool. Audit guidance
  requires a supported comparison before treating drift as a current bug.
- Evidence. Candidate reads against saved records distinguished older
  reviews from supported controls. Negative tests cover damaged data,
  invalid identity, cutover and mixed failures. Browser tests with
  controlled responses verify single and multiple sessions. Verify live
  reads after activation.

## Reviewed sources

- `governance-operations-console@254b9975f6983753b7ccedbc79d1c2e4b3e730bf` from [governance-operations-console #224](https://github.com/mfshaf7/governance-operations-console/pull/224)
- `operator-orchestration-service@424d6e173a75533f9b59247a82cdca024b16c503` from [operator-orchestration-service #462](https://github.com/mfshaf7/operator-orchestration-service/pull/462)
- `workspace-governance@41042ae1eb8d08cf1f143a45127763adc8e496a0` from [workspace-governance #332](https://github.com/mfshaf7/workspace-governance/pull/332)

## Decision

Approved for dev-integration only, subject to the exact revisions in the
[composition decision](2026-10-24-configurable-ai-routing.md). Revert
the paired source bindings together if a supported review changes or a
failure is masked. No data migration. Retire this classification with the
associated pre-release history. Preserve released customer commitments.
