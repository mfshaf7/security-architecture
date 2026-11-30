# Shared project runtime isolation assurance

## Summary

Feature #1409 qualified the shared project development runtime in disposable
dev-integration. The Console closed #1410, #1411, #1412 and #1414 from one
finalized Review Packet. This review records #1413's isolation judgment and
the evidence required by the separate publication checkpoint.

## Scope Delta

| Reviewed source | Exact revision |
| --- | --- |
| Platform browser and capacity qualification | `db8a0666fa00aaed6902859efda54498199fb66f`, merged as `1b0ff3f05bd8843b05b6304e5eb1e063880919d1` in [Platform PR #401](https://github.com/mfshaf7/platform-engineering/pull/401) |
| Broker in the connected browser rehearsal | `ef98d869fc8be2af9a510040c677ded504f9f3d5` |
| Console in the connected browser rehearsal | `033085522e963d35b4becdfae1892b9161c71899` |

The finalized Platform Review Packet has digest
`sha256:afb10d61b9a7662a8d7b91268d69f115b2d3f19ede5ce883d06fdaef387d162f`.
Its final exact browser run has receipt
`sha256:46ce5e5ccf34f1db738ccdc5c34a5674fd7c93c032271f6b7b373b589d27dc65`.
Delivery accepted all three cases against the reviewed Platform head.

## Review Areas

- **Browser isolation.** The Windows browser rendered the admitted project
  under its approved Console parent and displayed the exact saved source
  manifest. Two project hosts shared the preview port and kept separate
  cookies and local storage. The wrong embedding parent and inactive
  project host were denied. The attempted write to the Console from the
  preview sent no requests. The original project retained its browser data.
- **Network access and capacity.** Earlier paired-app integration on
  Platform `721ff3a570784e2db935825c5475c7b49d642b56` and Broker
  `60312a8880de9ad41db6490a5181e324774ac117` checked approved frontend-to-API
  access, denial of foreign namespaces and protected services, and reuse
  of the approved dependency cache. The exact reviewed Platform head then
  passed the real Kubernetes quota case. The 300 millicore quota refused a
  concurrent transfer, the over-budget run failed, and the existing pair
  stayed ready on the same manifest.
- **Custody and recovery.** The existing [Delivery runtime custody
  review](../components/2026-11-29-delivery-project-runtime-custody.md)
  defines the source approval and project boundaries. The connected Reset
  and Cancel check sent zero writes, preserved the volume and instance
  revision, and read the retained data after Resume. The source-only flow
  rejected Run without dispatching an owner operation or creating a
  workload. Disposable namespaces were removed after verification.
- **Evidence controls.** The evidence profile binds each named browser
  case to the three reviewed source revisions. Missing receipts, mismatched
  source, incomplete cleanup and altered observations fail verification.
  A port assignment or a document by itself cannot satisfy these checks.

## Decision

`approved` for the isolated qualification and Feature #1409 assurance.
The production and stage runtime remain outside this evidence. Feature
#1415 requires the recorded later-stage operator checkpoint before
implementation. Its source, activation and recovery must go through the
existing publication authority.
