# Console integrity connection review

## Summary

- decision: `approved-with-findings`
- Landing Unit Decision: `child_isolated_landing_unit`, `security-console-connection-1221`.

This local maintenance review extends the
[previous release review](2026-12-21-repository-control-verification.md).
Both existing findings and scope restrictions in the
[repository lifecycle review](2026-12-21-repository-lifecycle.md) remain open.

- [Review platform-engineering #424](https://github.com/mfshaf7/platform-engineering/pull/424) for `platform-engineering@d35cd8a3f971d0e5cb497f62d070946256b9502f`

Reviewed source tree `platform-engineering-tree@5f1ffe25beb73c49e5f238e0349b2a09e82a7a2a`.

## Scope Delta

The existing local supervisor starts the fixed helper through the admitted
Windows distribution. The helper checks its own installation and admission
before it waits for a fixed acknowledgement on its own input pipe. Loss of
the connection at this point cannot perform image work or create incident
state. Inspection and confirmation each get at most one new connection
before release. Repair has no such retry. Neither a lost result nor a
contradictory report authorizes automatic recovery.

## Review Areas

- Runtime. Both ends check the installed identity. The handshake coordinates
  execution within the existing trusted local host boundary. It grants no
  new identity or protection against a compromised administrator. Arguments,
  root file ownership checks, operation lock, timeout and image admission
  remain bounded. A cache request uses only an already delegated service
  group, with no new capability, daemon, global reclaim or permanent tuning.
- Delivery. Check the reviewed tool and policy in the installed location and
  refresh the private storage copy. A different helper, policy, boot, action
  or unsupported result blocks release. The project and repository decisions
  retain the same source set and share the reviewed Platform revision and tree.
- Evidence. Local tests covered interrupted pipes, changed identity, partial
  reports, retained incidents and owner readiness. The Windows bridge exercise
  used an unprivileged process and a private marker. Operating confirmation
  is required separately after installation.
- Data. No additional secrets, repository access, mutable storage permission,
  personal account, public endpoint or application data are admitted.

## Decision

Keep the existing local scope and conditions. Verify the two installed copies,
image and consumer confirmation, scheduled renewal and installed Console reads.
If checks fail, preserve incident evidence and roll back the approved source
pair and both installed copies together. A successful activation by itself
does not establish cold-boot reliability.
