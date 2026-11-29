# Delivery saved-project runtime source review

## Summary

The Delivery Work Session editor can run the last confirmed save for an
admitted project. It uses the existing Prototype editor controls and the
same owner-backed setup and run journal.

## Scope Delta

[Console #206](https://github.com/mfshaf7/governance-operations-console/pull/206)
at head `a33f714acc419abcf3c5476d078566e01528e51e` consumes
[Broker #443](https://github.com/mfshaf7/operator-orchestration-service/pull/443)
and [Platform #397](https://github.com/mfshaf7/platform-engineering/pull/397).
It builds on the separately reviewed editor path repairs.

## Review Areas

- Identity and delivery. The Console authorizes each same-origin route,
  validates the numeric Work Session selector and uses its server-only
  caller binding. Broker and Platform retain custody of source, setup and
  runtime authority.
- Runtime. Run names the exact saved revision, digest and configuration.
  Status reads require canonical owner identity and the original command.
  The editor can display an owner-confirmed browser address.
- Evidence. The exact candidate passed the owner checks and the disposable
  real Git and K3s round trip against merged Broker and Platform source.
  The owner refused an unbound work item and an unsaved digest. Shutdown
  removed the disposable namespace.

## Decision

`approved` for the exact source head under delegated review. The accepted
Epic plan retains its separate operating qualification and activation gates.
