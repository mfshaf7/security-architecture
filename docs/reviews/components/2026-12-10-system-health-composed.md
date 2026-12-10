# System Health diagnostics and register readback

## Summary

Accept the existing composed Console runtime for the selected-service Health
advisor and the reviewed register and repository completion changes. The
[Console](https://github.com/mfshaf7/governance-operations-console/pull/219)
reviewed head is `1c4db4126c308b2b74159b885d189f42576d9393`, merged as `9b6946557a9b46383f4cc3ed20c7d34317df881c`.
The [Broker](https://github.com/mfshaf7/operator-orchestration-service/pull/457)
reviewed head is `c1968e70943c9bdef728aa3307d7448fcef82b0a`, merged as `710c14d95aa1f4b88726506df06fcb1d41c9e558`.
The [Platform](https://github.com/mfshaf7/platform-engineering/pull/403)
candidate is `0a670d4804d7516e230688bb2d9c4be6c37738f1` with exact tree `6388522fd3f53426bcfaa80bcd7c4abf581ebe91`.
The squashed Console and Broker trees match their reviewed source.

## Scope Delta

Platform adds bounded component observations and a dedicated diagnostics task
to the existing governed gateway. The Broker checks the selected service,
source reference, and read-only scope before context admission and dispatch.
The Console exposes those checks and a manually invoked advisor. Proposal
and Repositories count results retain the other register filters. Repository
completion uses the original close command and recorded owner outcome.

## Review Areas

- System Health uses normalized, allowlisted workload and startup observations.
  Raw logs, credentials and unrestricted commands remain outside the projection.
  The local recovery guide describes read-only checks and points to owner operations.
- The advisor follows the existing operator session, CGG and model selection
  boundaries. Editable fields, unrecognized components and mismatched references
  are refused. Model replies carry the original audit, admission and invocation
  evidence. A reply cannot approve recovery or mutate an owner record.
- Connected rehearsal traversed the candidate Console HTTP entry, Broker,
  CGG, and Platform Gateway with isolated service observations and the installed
  Ollama model. CPU served only the isolated rehearsal because GPU warmup did
  not complete. Read-only guidance now fits the required single-service check
  in the bounded local context. The successful reply was read back with its
  provider and linked receipts. Existing commissioned provider routes are preserved.
- The connected Repository completion rehearsal exercised the original request
  against the Broker and isolated Platform revocation outcomes, confirming one
  merge and one cleanup. Candidate register readbacks checked bounded pages
  and preservation of search and source criteria.
- Full owner validation and the exact reviewed hosted checks passed. The prior
  accepted composition and verified frontend artifact remain the rollback
  reference.

The [Broker change record](https://github.com/mfshaf7/operator-orchestration-service/blob/710c14d95aa1f4b88726506df06fcb1d41c9e558/docs/records/change-records/2026-12-10-system-health-register-readback.md)
describes its implementation boundary.

## Decision

Approved for these exact revisions in the
[accepted composition](2026-10-24-configurable-ai-routing.md).
The existing Project Runtime acceptance binds the same source set and
retains its private configuration digest and reviewed admissions.
Authenticated live readback after Platform activation provides operating evidence.
