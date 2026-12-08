# Repository Control verification rehearsal

## Decision

Approve one application verification change for the public synthetic repository
`mfshaf7-workspace/delivery-source-rehearsal` (GitHub ID `1467144992`) in disposable
installation `instance:repository-control-item-52-20261209`. The current operator authorized the
item 52 rehearsal. The authority is bound to startup
`accepted-idea-delivery-mutation-smoke-mfshaf7-20261208T225946Z` and expires at `2026-12-09T03:59:46Z`.

The approved operation is `configure-verification` through the existing
repository owner workflow. Retain the existing automated checks and add a
manual check of the synthetic repository’s documentation. Review the actual
file change, isolate it to the prepared verification files, and require fresh
approval and the existing GitHub `validate` check on the exact PR head.
Workflow-file changes stay outside this scope.

## Bound evidence

- Platform snapshot `7beca1854204b917100aacfe0941a82664559ca1`, tree `71e546328ef0e120370c6b8bd3b9d3b0144a2622`
- Workspace Governance revision `c2cc5f3ef0bd7962f8a99ac89e130a1f193935f5`
- Scope digest `sha256:a1b6c254a326e6134984feaf4c38ec4bc1a8a9cc4529d48a0326c1d241095432`
- Companion [decision](2026-12-09-repository-control-verification-rehearsal.yaml)
- Previous [verification-only scope](2026-12-01-sandbox-verification-verification.md)

The GitHub App read confirmed its repository-specific installation. GitHub
reported protected `main`, independent approval after the latest push,
admin enforcement and `validate` as a required check. The disposable owner’s
26 native, service and HTTP checks passed against the candidate Broker.

Bind the generated bootstrap branch, exact source intent and session before
credential issue. Require ordinary GitHub merge enforcement. Confirm merged
readback and credential revocation through the same request. Preserve the
sandbox PR as evidence and retire the temporary runtime resources after the
result is recorded. The working Console and its project records are outside
this review.
