# Delivery PI board and reviewed carryover security delta

## Summary

Delivery uses a PI-scoped Execution board and canonical status and summary
reads. A reviewed carryover command moves eligible unfinished work to a
dated planning increment. This review covers the approved local composition.

## Scope Delta

- `platform-engineering@974fddf96749166efdc6df29912c9d3644a3c296` from PR #405.
- `operator-orchestration-service@da6c4ae75bb1b7af106f4a036aeddc79192f7ef4` from PR #459.
- `governance-operations-console@4b3c3779581d6719a1f408a57bbc589d25dde49a` from PR #221.
- `platform-engineering-tree@64de7bb9d05f9aead1a2a19cba675c56c1d40eeb`

The landed source trees match the exact Gary heads exercised in the rehearsal.
The existing [PI Planning review](2026-11-22-pi-planning-delivery-composed.md)
establishes the Catalog calendar and planning ownership.

## Review Areas

- Delivery and runtime. The native projection uses the existing authenticated
  endpoint boundary and applies the existing non-admin reader's OpenProject
  visibility. Pages and exact Epic reads remain bounded and read-only. The
  Broker and Console validate the requested PI and exact package binding.
- The carryover writer requires a Console-specific credential and matches the
  current Console session principal, admitted operator, and command operator.
  It verifies the approved source revision, destination
  objective and saved calendar, parent and dependency dates, active work
  session locks, and the work item's expected source PI, status and native
  lock version. Its recorded outcomes distinguish rejection and partial
  failure. Completed work keeps its original assignment. The receipt is
  bound to the recorded command, Epic and accountable operator.
- Identity, secrets, and AI. Existing caller and writer identities, secret
  custody, role checks and Project Runtime setup remain in effect. The
  operator reviews each carryover decision before submission.
- Disposable operating evidence. The native projection denied unauthenticated
  reads and mutation requests. The connected Console, Broker and OpenProject
  run moved one unfinished Ready record after confirmation, preserved
  completed work, read both PIs, and recovered the exact receipt after a
  deliberately lost response. The previous failed command left its assignment
  and reviewable receipt intact. Owner tests and the desktop rehearsal passed.

## Decision

Approved for local activation of these exact reviewed sources. Retain the
preceding accepted composition as rollback evidence. Verify the installed
native read and authenticated Console after activation. Live planning data
remains under its normal accountable command path.
