# Delivery project runtime custody source review

## Summary

Review Delivery access to saved-project setup and the original runtime history,
including the handoff of a compatible project from Prototype. Platform retains
control of admitted runtime state. The Broker still owns source authorization.

## Scope Delta

Broker [#443](https://github.com/mfshaf7/operator-orchestration-service/pull/443)
at `809a306a9056d2d0ff469510f844883f4a107dc0` adds the bounded Work Session
routes. Platform [#397](https://github.com/mfshaf7/platform-engineering/pull/397)
at `be8d4ed6cff8f5530b96193822831de294cea5af` preserves custody of retained
runtime state once Platform has independently admitted Delivery for the same
project. The editor repair has its own change record and review.

## Review Areas

- Identity and delivery. The route requires caller-specific credentials and
  the bound operator and Work Session. Caller input cannot choose a different
  project, setup, source worktree or host path. A new Run still requires the
  exact current setup and explicitly saved source under a current source lease.
- Runtime. The private admission requires the same complete runtime scope
  and stable project reference. Only the approved Prototype-to-Delivery
  transition can read a previous subject's run. Stop and Resume apply the
  existing qualified-instance and build checks. A stale Prototype subject
  cannot make a new source build after the transition.
- Evidence. Real Git coverage verifies changed custody, an expired source
  lease, an undispatched predecessor and lost acknowledgement recovery. The
  disposable K3s run read back the original operation after handoff, kept the
  exact setup revision and read the updated frontend and API from the saved
  Delivery source. Broker's hosted test and owner validation passed.

## Decision

`approved` for the exact source boundary under delegated review. Platform
lands first. Keep independent operating and isolation acceptance, exact
composition review, and live verification in the approved Epic plan.
