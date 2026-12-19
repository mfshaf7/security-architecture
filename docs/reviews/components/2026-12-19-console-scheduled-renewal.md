# Console scheduled credential renewal and health checks

## Summary

Local edits in a developer checkout prevented the running Console from
renewing access before any request reached the credential provider. The
[Platform change](https://github.com/mfshaf7/platform-engineering/pull/420) separates activation from the two recurring jobs.
The [activation decision](2026-10-24-configurable-ai-routing.yaml) binds
`platform-engineering@ff0614eee35811cc1e6e2ff3ae0f30cb3bfffa50` and
`platform-engineering-tree@f43729cc32c17b0fcf28ef5ebd2f7c3825f624da`.
See [the operating diagram](https://github.com/mfshaf7/platform-engineering/blob/ff0614eee35811cc1e6e2ff3ae0f30cb3bfffa50/products/governance-operations-console/runbooks/operate-complete-runtime.md#how-scheduled-renewal-works).

## Scope Delta

Only the existing local development installation is in scope. Activation
requires reviewed sources and installs an independent private Git copy of
the accepted Platform revision. The two existing user services verify their
launcher, revision, tree and file contents before importing Console code.
The OS, Python libraries, user account and user service definitions remain
trusted. This protects against accidental development changes. It cannot
protect against a compromised account that can replace its own service units.

## Review Areas

- Identity and secrets. Existing credentials keep their original recipients,
  permissions and expiry checks. The scheduled job compares approved profile
  definitions to the last fetched published versions and reads the live
  runner session before delivery. A suspended profile blocks issuance.
  No additional credentials go into the installed source copy.
- Delivery. Each job checks the last fetched Security main, the reviewed
  commits, installed policies and the active release. Edited files and
  unpublished branches cannot provide approval. Missing evidence or a
  revoked decision stops the affected job. Remote changes take effect
  here after fetch. The installation still needs the local commit stores.
- Runtime. Existing locks and readiness checks protect lifecycle operations.
  Health observations expire independently. The installer keeps the current
  and previous copy and preserves unexpected edits for inspection.
- AI. No model selection, account grant, prompt flow or delegated action
  changes. The project runtime configuration stays fixed.

## Decision

Approved for this exact local composition. The isolated tests covered
unpublished edits, revocation, suspension, release mismatch and changed
launcher or source files. Activation and live evidence remain separate.
Verify both timer results, credential consumption and fresh observations.
For rollback, restore the previous accepted Platform and Security pair and
reactivate through the existing procedure. No managed rollout is authorized.
