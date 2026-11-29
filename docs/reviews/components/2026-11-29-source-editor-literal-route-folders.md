# Literal route folders in governed source drafts

## Summary

Review the shared source editor's handling of Next.js route directories.
Operators can import an ordinary route file and retain its literal name
through the governed draft, exact review and managed Git commit.

## Scope Delta

Broker [#445](https://github.com/mfshaf7/operator-orchestration-service/pull/445)
at `afee80b4d33db8506ed205a82eb17980ac43471e` implements the owner
validation. Console [#205](https://github.com/mfshaf7/governance-operations-console/pull/205)
at `ab787754724561c33dcbd3fca9d21ed49b4f041f` uses that path grammar in
import, file selection and both draft projections.

## Review Areas

- Identity and credentials. A valid path expands only the portable filename
  grammar within the existing owner-bound worktree. Secret-sensitive paths,
  `.git`, traversal and unrelated source selection remain blocked.
- Delivery and AI. Save retains an inert text draft. Explicit acceptance
  and Gary's existing source custody still govern the resulting commit.
  Assistant proposals continue to enforce the selected source and allowed
  project scope.
- Runtime and evidence. Dynamic and catch-all forms are permitted as
  literal directory segments, with ordinary source filenames. The Broker
  real Git test commits the exact bracketed file and replays its original
  result. Console parsing and import tests pass both route and refusal
  cases. Full local owner tests, build and dependency audit passed.

## Decision

`approved` for the exact source heads under delegated review. Land the
Broker before the Console and qualify the coupled editor in preview before
live activation.
