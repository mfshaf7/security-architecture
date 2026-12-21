# Context privacy and test evidence review

## Summary

- Decision is `approved-with-findings`.
- The security review is a separate landing unit, `child_isolated_landing_unit` (`security-test-finish-1221`).

The [previous connection review](2026-12-21-console-integrity-connection.md)
and [repository lifecycle review](2026-12-21-repository-lifecycle.md)
retain their conditions and open findings. The to-do and Telegram
repositories are listed for test traceability only.

- [Review context-governance-gateway #39](https://github.com/mfshaf7/context-governance-gateway/pull/39) for `context-governance-gateway@50adc787e3945796b2973805f423e07124f0b3f4`
- [Review workspace-governance #335](https://github.com/mfshaf7/workspace-governance/pull/335) for `workspace-governance@97bf6d17f95fa59fbe65494173517cb5573422c1`
- [Review platform-engineering #425](https://github.com/mfshaf7/platform-engineering/pull/425) for `platform-engineering@f4eda1ae7043d16cb6c11b646361c37e47fd89e1`
- [Review workspace-governance-control-fabric #131](https://github.com/mfshaf7/workspace-governance-control-fabric/pull/131) for `workspace-governance-control-fabric@f31645402cc7394693d146f40326c2d6ae5493f7`
- [Review operator-orchestration-service #468](https://github.com/mfshaf7/operator-orchestration-service/pull/468) for `operator-orchestration-service@ed8eb26e98d7de712cbfae99aac800207f7c6958`
- [Review governance-operations-console #232](https://github.com/mfshaf7/governance-operations-console/pull/232) for `governance-operations-console@336a2fc9eddfd002bbd6288cd0c21c9dc2f508a5`
- [Review workspace-prototype-studio #49](https://github.com/mfshaf7/workspace-prototype-studio/pull/49) for `workspace-prototype-studio@3d6d9ce76a8240355ed60139df91da2be0c6862b`
- [Review console-todo-1275 #9](https://github.com/mfshaf7-workspace/console-todo-1275/pull/9) for `console-todo-1275@eccf5d36fcde0c3f9411773665c5397459ed5661`
- [Review openclaw-telegram-enhanced #24](https://github.com/mfshaf7/openclaw-telegram-enhanced/pull/24) for `openclaw-telegram-enhanced@e46e9e3ea331a460e28b24e759f1a8ea740fa46d`

Reviewed Platform tree `platform-engineering-tree@4ca805778077f450ebba9ebab176441207582db6`.

## Governance worker verification, 21 December 2026

[Build 50803556694](https://github.com/mfshaf7/workspace-governance-control-fabric/actions/runs/50803556694) published
`ghcr.io/mfshaf7/workspace-governance-control-fabric-worker@sha256:fe716010685be1b492ef430e3a68d888a48c2a694e7da0a60248756bcd1faccf` from
`workspace-governance-control-fabric@f31645402cc7394693d146f40326c2d6ae5493f7`.
The initial review advanced the source but retained the previous worker
image. The running worker reported the older revision and readiness failed.
The corrected decision changes only the image digest. Verify the release
metadata against the reviewed commit before switching, then require the
running worker to report that revision and the expected queue and identity.
Keep the existing activation evidence, access restrictions and findings.

## Scope Delta

The Context Governance Gateway applies its existing detection policy to
command headers, argument displays, source fields and secondary failure
samples. It recognizes quoted assignments and sensitive command options.
Stored derived records are checked when returned or reused. Originals stay
under the existing custody policy. No migration or retrospective clearance
of stored records is included.

The OpenProject adapter test checks that an unavailable Delivery snapshot
caused the refusal. It changes no runtime access or identity. The other
owners update tests, test selection, review guidance and validation, including
the changed-test check used by Governance. They add no production route.

## Review Areas

- Identity and secrets. The caller check still precedes saved projection
  reads. The command itself executes as before. Original arguments and
  captured bytes remain sensitive. Do not pass real credentials to commands.
  Detection cannot recognize every encoding, arbitrary value or older
  disclosure. A failed read requires a fresh authorized projection.
- Runtime and AI. The adapter checks the admission decision and rejects
  exposed packet or receipt values. No model invocation, grant, approval,
  new data store or access to the raw artifact is added.
- Delivery. The same synthetic cases exposed markers in 18 original results
  and zero updated results. Five further quoting and argument cases passed.
  Tests cover the original digest, safely readable history, refusal of
  affected HTTP, CLI, adapter and replay results, and unchanged saved data.
  Owner checks also cover the assembled service image, specific refusal
  reasons and the existing Proposal browser workflow. These tests establish
  behavior for their inputs. They cannot establish historical exposure.

## Decision

Keep the existing local scope. Verify image identity, scheduled credential
renewal and live reads after installation. If verification fails, restrict
affected reads, preserve the evidence and restore a matched, reviewed set
of source revisions and security bindings. Do not return unsafe records
through an earlier reader. Do not replay a repository lifecycle action.
