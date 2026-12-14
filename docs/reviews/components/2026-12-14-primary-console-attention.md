# Primary Console attention and recent activity

## Summary

This review covers the local [accepted composition](2026-10-24-configurable-ai-routing.md).
The change separates current Delivery attention from package counts and
reduces data sent to the primary Console.

## Scope Delta

- `governance-operations-console@ed0c25151f83fa5070fa7b89ccec45452739fe2a` from [the Console change](https://github.com/mfshaf7/governance-operations-console/pull/222)
- Previous Console revision `4b3c3779581d6719a1f408a57bbc589d25dde49a`

## Review Areas

- Identity and secrets. The same authenticated reads use the existing
  service connections. The event digest compares one loaded window after
  authorization. It grants no access, supplies no endpoint or cursor and
  causes no cross-session reuse. No additional secret is stored.
- Delivery and runtime. Current package status and item actions have
  separate failure paths. The server checks the original operation window
  before omitting resolved history. The original count determines coverage.
  Prototype lifecycle confirmations remain available. The primary views
  cannot approve, publish or mutate a record.
- AI. The agent still receives bounded counts for Delivery. Its automatic
  context does not include the new package records. The embedded and floating
  agents keep separate conversations. Current requests retain
  their original context while in flight.
- Verification. Source validation, browser checks and the production build
  cover unresolved actions, stale sources, activity paging and independent
  selection. A live readback is required after acceptance.

## Decision

Approved for this exact local composition. Verify owner coverage, current
routes and history after activation. Roll back with the previous reviewed
source pair if required. Production authority and AI permissions are unchanged.
