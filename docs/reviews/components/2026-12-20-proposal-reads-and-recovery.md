# Proposal reads and recovery

## Summary

The [local release decision](2026-10-24-configurable-ai-routing.md) binds the
Console and workflow service to the reviewed versions below.

- [Review operator-orchestration-service #465](https://github.com/mfshaf7/operator-orchestration-service/pull/465) for `operator-orchestration-service@dd6a710fa4624071ac9c736288413ec133d06786`
- [Review governance-operations-console #227](https://github.com/mfshaf7/governance-operations-console/pull/227) for `governance-operations-console@6e530f99188f74f250a54cfbb96dbbd96cea6a5f`

## Scope Delta

The service adds an authenticated summary read for Proposal counts, priority
actions, repository requests and handoffs. It stores a rebuildable SQLite
index under the existing private work-state directory. The register, exact
record and history remain separate. Capture applies input limits and a
handoff rechecks the source before starting a target operation.

## Review Areas

- Identity and secrets. The overview requires the dedicated Console identity.
  A shared secret or another authenticated caller fails before reading records.
  Access checks still apply on reuse and on history continuation. Access loss
  clears affected results and the browser ignores late replies. The browser
  receives no source credentials.
- Runtime. The index includes titles and routing data and requires the same
  private handling as the source. Its directory and file are created with
  owner-only permissions. Reuse checks scope and revisions. Damage requires
  rebuilding from source. Derived data cannot authorize a write. Losing an
  exact read must leave the action unavailable.
- Delivery. The new OpenProject collection call uses GET. Handoff still uses
  the original authorization, version check and recorded outcome. Browser
  tests covered retry without repeating an operation, keyboard focus, access
  loss and capture limits. The service passed 2,238 tests and the image
  checks. The Console passed 1,279 semantic and 21 isolated browser checks.
- AI. Advisor context receives bounded information. No new provider, automatic
  submission, AI approval or access to a new source is permitted.

## Decision

Approved for the existing local dev-integration installation at these two
revisions. Verify private storage, source access, installed reads, background
jobs and the backup after activation. Simulated failures do not establish
observed behavior on the installed service. If access, counts or handoffs
regress, restore the previous paired source and decision together. Preserve
authoritative records. Customer release and production remain outside scope.
