# Console Delivery workflow maintenance

## Summary

This release recovers interrupted Delivery operations, lets operators
correct an unstarted story's repository and continue an admitted source
edit, and clarifies the affected Console forms and PI register.

## Scope Delta

| Owner | Reviewed merged revision |
| --- | --- |
| Broker, PR #447 | `0d841e0c423028fcd3e6c56019b90ce874f83f24` |
| Console, PR #208 | `8013df2a1ffff0d0cbb3758af51d500936ad8dff` |
| Platform | `f8780c6093e0d2524a39b858d1205fc05c868b90` |

The existing Platform policy continues to govern the composition. Epic
#1384 remains at Feature #1403 and retains its project-runtime admission
decisions.

## Review Areas

- Identity and source access. The Broker uses existing caller, repository,
  source session and branch bindings. Follow-up edits recheck the file digest
  and keep the prior source receipts. The bounded reader returns only the
  selected section of an eligible UTF-8 file.
- Delivery. Repository correction uses the current work item and OpenProject
  update version. The Broker checks for a Work Session under its existing
  mutation lock and the owner verifies the story is unstarted.
- Runtime and evidence. The disposable owner rehearsal recovered the original
  PI, Work Structure and Work Session results after interrupted replies.
  OpenProject verified repository correction. A separate source session
  rehearsal rejected stale content and applied two exact reviewed commits
  to one isolated branch. The new PI register was verified on owner-backed
  preview data.
- Release and rollback. The exact source PRs passed both owner check suites,
  including the Console build and the Broker API and worker smoke checks.
  Platform verified the prior live Console artifact with 2,712 files.
  Keep the prior decision and artifacts available for the existing rollback
  procedure, which preserves owner records.

## Decision

`approved` for the exact composed revisions with the current Platform policy.
The review covers Delivery maintenance and its Console presentation.
