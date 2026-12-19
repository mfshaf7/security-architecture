# Console test maintenance

## Summary

The [local release decision](2026-10-24-configurable-ai-routing.md) identifies
the exact source that the Console checks at startup. This review covers
the test changes in these four repositories.

- [Review platform-engineering #421](https://github.com/mfshaf7/platform-engineering/pull/421) for `platform-engineering@31838a021b077e8d3c4bfb4d4e91bcf645748717`
- [Review context-governance-gateway #38](https://github.com/mfshaf7/context-governance-gateway/pull/38) for `context-governance-gateway@a0045010bdf43ee9b50124b11099fd2b8e41b57f`
- [Review operator-orchestration-service #464](https://github.com/mfshaf7/operator-orchestration-service/pull/464) for `operator-orchestration-service@1c9b720dc06d83336c34d56cc2514abfa03dbe4c`
- [Review governance-operations-console #226](https://github.com/mfshaf7/governance-operations-console/pull/226) for `governance-operations-console@670e7d3fd29ea8b38cb6703d890f27b738e08a45`
- `platform-engineering-tree@f130c9089b45247c8c3b22d8793b3f4cbfdbed53`

## Scope Delta

The Console package adds a browser test command. The validation workflow
uses Ubuntu 24.04 because the locked Playwright version cannot install
Chromium on Ubuntu 26.04. The test launcher
runs the built Console on loopback with controlled responses. The Gateway
tests use temporary storage. The workflow service fetches an exact public
Prototype Studio revision for its closure tests. Platform uses one validation
entry point and retains the separate checks that require a cluster or image.

## Review Areas

- Identity and secrets. Browser checks do not reuse an existing server.
  The Studio fetch succeeds without a stored credential. These changes
  request no additional workflow permissions, service accounts or secrets.
- Delivery. The lockfiles and release jobs are unchanged. The two Studio
  checks run with the pinned source. A missing source fails the setup step
  in CI. The local suite still reports explicit skips without that input.
- Runtime. No application source, schema, network exposure, deployment
  policy or project configuration changed. The service image copies
  explicit runtime inputs and excludes the test helper. API health and
  worker refusal without authorization were checked locally.
- AI. The browser checks exercise presentation using controlled responses.
  They have no authority to approve a profile or call a live model.

## Decision

Approved for the existing local installation only. Build and browser
evidence covers the tested cases. The six Platform checks that require
native infrastructure remain conditional. Verify the active release and
both scheduled jobs after activation. If rollback is needed, restore
the preceding reviewed set together and use the existing activation
procedure. This review grants no stage or production rollout.
