# Proposal register opening and search

## Summary

The [local release decision](2026-10-24-configurable-ai-routing.md) binds the
Console and workflow service to the reviewed versions below.

- [Review operator-orchestration-service #466](https://github.com/mfshaf7/operator-orchestration-service/pull/466) for `operator-orchestration-service@3c2a580869b9523b54ec576bb3c641c3c236cd3c`
- [Review governance-operations-console #228](https://github.com/mfshaf7/governance-operations-console/pull/228) for `governance-operations-console@e41312b12d4727786a8d77c6c76cdafef1b8d802`

## Scope Delta

The existing authenticated register supplies the first page and counts for
up to 100 proposals together. Search still accepts 200 UTF-16 units. Only
the lowercase response can expand. The Console keeps counters on stored
content and suppresses them on transient searches. No new storage, identity,
privilege, provider, mutation, or external boundary is introduced.

## Review Areas

- Identity and confidentiality. The register authenticates the caller before
  reading records. Continuations bind the caller and selection. Counts carry
  a separate position. They never add off-page proposal bodies to the
  response. Denial clears protected results, including an open record.
- Runtime. Only the unfiltered opening permits a first page of 25, 50 or 100
  visible rows. An ordinary unchanged check may return 204. A row version
  cannot suppress a requested count. Incomplete counts are withheld. The
  service checks for source edits across count windows. Existing source
  versions and boundaries detect changes but cannot guarantee a single
  database snapshot across requests. Inspect the original before acting.
- Delivery. Existing handoff, review and deployment permissions still apply.
  Real Console and service tests with simulated data covered page sizes, edits,
  lost access, retry, space-only search, Unicode limits and 10,000 proposals.
  Local checks passed for 2,244 service tests, both service images, 1,281
  Console tests and 22 desktop browser checks. No live submission was used.
- AI. The change adds no model calls, tools, additional context or decisions.
  A link from AI activity opens the selected completed proposal in History.

## Decision

Approved for the existing local dev-integration installation at these two
revisions. Verify private storage, source access, installed reads, background
jobs and the backup after activation. Simulated failures do not establish
observed behavior on the installed service. If access, counts or handoffs
regress, restore the previous paired source and decision together. Preserve
authoritative records. Customer release and production remain outside scope.
