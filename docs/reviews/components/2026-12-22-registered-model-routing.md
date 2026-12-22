# Registered model routing for the local Console

## Summary

The existing single-operator installation remains `approved-with-findings`.
Keep the [profile review](2026-12-22-model-policy-recovery.md),
[local recovery restrictions](2026-12-22-native-recovery.md) and
[repository restrictions](2026-12-21-repository-lifecycle.md) in force.

- [Review platform-engineering #435](https://github.com/mfshaf7/platform-engineering/pull/435) for `platform-engineering@74d0d2cd4e84fbdd6f973fc1659a9c787361b8c2`
- [Review operator-orchestration-service #471](https://github.com/mfshaf7/operator-orchestration-service/pull/471) for `operator-orchestration-service@239577b4d902e5dde1c7b2a434e1f4fdb1d94534`
- [Review governance-operations-console #236](https://github.com/mfshaf7/governance-operations-console/pull/236) for `governance-operations-console@a06a81d27fc74292648d9e17349959cd7153c2e9`

Reviewed Platform tree `platform-engineering-tree@0d1f4ccb857bcdae9391d213e929109fa3ce3c68`.

## Scope Delta

The managed gateway uses the saved registry for model selection. Profile
permissions and registration still govern use of each task. An explicit
empty choice blocks dispatch. The standalone provider check requires an
explicit independent startup. The service exposes assignment behavior to
the Console, which requires the matching revision and digest for editing.

## Review Areas

- Identity and secrets. Existing operator, service and task permissions still
  apply. No new credentials, account enrollment or provider permissions.
  Treat all processes under the local operator identity as trusted.
- Runtime. A missing overlay cannot silently change a managed installation
  to standalone mode. Startup admits only the existing connection types.
  Model availability, policy readiness and successful replies are distinct.
- AI. An assignment failure requires an audited denial for the correct task
  and zero attempts. The invocation journal preserves that result across
  setting changes. A stale reply or outage gives no authority to retry.
  Local models still require a matching runtime version and model digest.
- Delivery. The copy of the registry retained all ten assignments across
  six profiles after removal, inheritance and two restorations. These checks
  used no provider. Installed execution requires separate evidence.

## Decision

Require all three reviewed sources together and a verified recovery
checkpoint. If the installation fails verification, restore the preceding
reviewed composition together. Preserve operation history. Credentials,
the worker image and the activation scope stay unchanged. Experimental
providers remain outside this installation's verified account coverage.
