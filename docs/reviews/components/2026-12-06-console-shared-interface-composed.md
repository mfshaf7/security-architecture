# Console shared interface maintenance

## Summary

The review covers the exact Console frontend source in [Console PR #214](https://github.com/mfshaf7/governance-operations-console/pull/214), reviewed head `6ad41c8402aa6a77368d076c7a6a8b307627d450` and tree `0723e9e3779a74fabb16d61e9a2260e569426981`.

The merged source is `governance-operations-console@ecc32606126f6eb9b281808a20dee17808d73e1e`. Its tree equals the exact reviewed candidate, and the required hosted repository check passed.

## Scope Delta

The release changes the approved Console presentation and client interactions for activity, agents, Delivery review, Build Tree, and PI Planning and Calendar. Existing operator identity, repository credentials, provider and model scopes, saved-work custody, and canonical command authorization apply. The deferred System Health routes and diagnostic advisor are absent from this release.

## Review Areas

- Identity and secrets. The Console continues to use its existing server-held configuration and canonical owner reads. Activity destinations use closed workspace routes and admitted record references. The read-only rehearsal followed #1384 to its recorded Technical Plan and back to the original activity detail with canonical writes blocked.
- Delivery and runtime. The blocker result identifies a return to Ready or In Progress only when the original applied result proves the matching work item, the cleared blocker and the canonical status. Reviewed operations retain their existing approval. The frontend build supplies the same immutable release identity to the browser and its read endpoint. Platform checks the selected standalone artifact at activation.
- AI. Recovery and reset do not submit an invocation. The focused checks verified deliberate confirmation, rejection retaining the unsent draft, preserved owner history, and explicit context selection in the existing requests. Broker and CGG keep their current authority and revision pins.
- Evidence. Locked dependency install, repository and architecture validation, 1,222 semantic checks, typecheck and production build passed. Thirty-one browser checks passed. The candidate completed the connected #1384 read and return exercise on the standalone build. One optional historical conformance fixture was unavailable. The connected read from the current owner supplied operating evidence for the actual activity and plan entry path.

## Decision

Approve maintenance publication for the exact Console merge after the required hosted check, accountable review and equality with the reviewed tree. The existing Platform, Workspace Governance, Control Fabric, Context Gateway, Broker and Prototype Studio source revisions and the admitted private runtime configuration remain the composition boundary. Complete acceptance at the normal live readback after Platform activation. The approved scope excludes an installation release or a new runtime capability.
