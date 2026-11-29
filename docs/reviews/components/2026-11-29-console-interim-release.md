# Console interim release through Feature #1399

## Summary

The operator approved one interim release for the reviewed maintenance
batch, source editor repair and completed Epic #1384 source through Feature
#1399. The next feature stays at its planning checkpoint. The release uses
the current complete-runtime policy. Project runtime admission stays
disabled pending the Epic's recorded isolation and activation decisions.

## Scope Delta

Platform #395, #396 and #397 provide the reviewed setup read, preview and
custody contracts. Broker #441–#445 provide the corresponding runtime
integration, Work Session verification readback and editor fixes. Console
#203–#206 carry the Prototype and Delivery source integration, work-group
readouts, external links and editor behavior.

| Owner | Selected revision |
| --- | --- |
| Platform | `f8780c6093e0d2524a39b858d1205fc05c868b90` |
| Broker | `d72a844642032cb281e231b18e3446dfef83aa72` |
| Console | `0cb7ea11779dee6618fda8da9939387718dc13b0` |

## Review Areas

- Identity and secrets. Existing authenticated role bindings and policy
  remain in force. Source discovery excludes credential-sensitive files.
  Standard literal route directories are eligible within the same bounds.
- Delivery. Work Session display uses the reviewed work group and retained
  command result. Source evidence and history remain attached to the
  original operation.
- Runtime. The exact current policy leaves project runtime admission
  disabled. Disposable integration exercised the selected Console, Broker
  and Platform source against real Git and K3s. The run served the exact
  saved revision, rejected unapproved inputs and removed its namespace.
- Validation and recovery. The exact Console repository checks, production
  build and 1,215 semantic tests passed. Thirty-two Platform runtime tests,
  Broker source path tests and both cross-owner Git editor tests passed.
  The previous running composition passed its status check and the retained
  frontend artifact passed hash verification. Live activation uses the
  existing Platform lifecycle and authoritative result readback.

## Decision

`approved` for the exact composed source under standing operator delegation.
Feature #1403 and the Epic's runtime isolation and activation decisions
retain their recorded state.
