# Workflow credential verification

## Summary

This delta review covers the local Dev Integration
[accepted composition](2026-10-24-configurable-ai-routing.md).

## Scope Delta

- `platform-engineering@82298f1d0104c0264ae84c5105c45c5838c540b8` from [PR 407](https://github.com/mfshaf7/platform-engineering/pull/407)
- `platform-engineering-tree@03669118f6e71d8ccc767dfc588d76cc48ada2a0`

## Review Areas

- Identity and secrets. The five existing identities keep their issuer,
  audience, installation, exact repository, scope and session checks.
  A single provider proof is used only within the current verification.
  A fresh read detects generation, caller, content or session changes.
  No credential, raw exception, response body or URL enters the new diagnostic.
- Delivery and runtime. Temporary read interruptions can retry once in the
  existing time budget. HTTP denials, invalid data, token creation and
  revocation are excluded. The existing 401 recovery, version guards,
  projected file checks and revocation after consumption remain in place.
  Focused tests reproduced a generation change, interrupted reads, denial,
  invalid data and diagnostic suppression.
- AI and data custody. No prompt, model, account scope, action authority or
  project configuration changes. Historical database maintenance is separate.

## Decision

Approved for this exact local composition. Verify the active source, timer
receipt, credential consumption and live dependencies after activation.
Use the preceding reviewed source pair for rollback. This decision adds no
production authority or provider access.
