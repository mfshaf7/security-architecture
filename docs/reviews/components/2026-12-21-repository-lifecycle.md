# Repository archive and restore review

## Summary

- decision: `approved-with-findings`
- reviewed on 21 December 2026 for the single-operator local development installation

The [earlier lifecycle review](2026-08-30-repository-lifecycle-authority.md)
covered the inactive foundation. This decision permits the two service
manifests to reference this review for **archive and unarchive only** in
`dev-integration`. The [account review](2026-11-05-repository-account-routing.md)
and the [credential renewal review](2026-12-19-console-scheduled-renewal.md)
still govern the connection. A separate decision must bind the final merged
revisions, Platform tree and worker image before any runtime switch.

## Scope Delta

Repository Control reviews the selected GitHub repository and the consequences
of making it read-only. Registry retains its independent registration and
retirement decisions. The workflow service checks the selected connection,
requires explicit confirmation and records each result. The control fabric
verifies the active registration and current references. Platform supplies the
short-lived credential only to the workflow service.

The review covered the 21 December candidates based on control fabric
`85bb66a`, workflow service `3c2a580`, Console `b4b1b4d` and Platform
`31838a0`. The authoritative policy remains the repository custody contract
at `workspace-governance@f5e06f3c6c480ffe3d48a79f24dfe84c8d0d0e8f`.
The services must bind the same review commit and file digest. Leave both
runtime switches off until the exact release has its own acceptance.

## Review Areas

- Identity and secrets. Use the dedicated organization App with Administration
  write and Metadata read. Limit the installation and each token to one
  authorized repository. Recheck the numeric repository ID, account,
  credential binding, version and grant. Keep the key in Vault. Reject
  redirects, other destinations, missing grants and other repository IDs.
  Personal credentials, provisioning tokens and browser-held tokens are
  outside this decision.
- Runtime. Confirm the active registration and inspect private and committed
  dependencies. Changes invalidate the reviewed action. Block archive on
  recorded consumers or incomplete evidence. Recheck the provider before
  changing it. Restoration needs the latest successful archive receipt.
  Preserve the request checkpoint, terminal receipts and history. Reconcile
  uncertain outcomes from provider state before retrying. The Console may
  read the history without permission to write.
- Delivery. Bind the policy, source review and active action list in both
  services. Enabling either service alone must fail closed. Retain the last
  accepted release and the full history directory. On rollback remove write
  access first and check the repository and recorded history independently.
  Stage, production, transfer, deletion and unattended changes are excluded.
- AI. No advisor, model, prompt or external callback can authorize this action.
  Keep private names, contents and credentials out of public evidence.

## Decision

The local rehearsal used real setup and registration reads, simulated provider
writes, and a scoped provider read with revocation. It checked added consumers,
replay, restoration, stale state and interrupted persistence. These tests leave
two findings with specific follow-up.

1. Platform and the Console must verify the final installation, renewal and
   readback on the designated disposable repository. Confirm the archive and
   linked reversal through the Console. Check the final writable state and both
   receipts. Stop on any mismatch. Keep the operating check open until recorded.
2. The control fabric only knows recorded dependencies. Require operator review
   before archiving. Limit this installation to the selected test repository.
   Additional targets and multi-user permissions require a separate scope
   review.

The accountable operator retains the decision on real actions. The source
author cannot attest to independent human review. Record delegated release
review separately from runtime evidence.
