# Console connection reuse and WSL fragmentation protection

## Summary

This review covers the local operator installation and its
[existing Console composition](2026-10-24-configurable-ai-routing.md).
The Windows client frequently outlived idle HTTP connections. New channels
needed contiguous buffers that the WSL kernel intermittently lacked.

## Scope Delta

- `platform-engineering@decf824a04023d93a093c69c099314e7509ea189` from [Platform #416](https://github.com/mfshaf7/platform-engineering/pull/416)
- `platform-engineering-tree@8f0f9b44d5abd41914e5c5b2b4baa5156ebbcf64`
- Includes the authenticated monitoring targets in [Platform #415](https://github.com/mfshaf7/platform-engineering/pull/415).
  Preserve the existing port assignments, paused workloads and original
  internal Services. Keep interactive qualification separate.

- `platform-engineering@d6f917df6e0b64ac6fd1f253cc61fe6c45f8b6ba` from [Platform #417](https://github.com/mfshaf7/platform-engineering/pull/417)
  supersedes the earlier revision for the kernel file reader.
- `platform-engineering-tree@889baa1dbf85f7a50304230a96656692b1746cef`

## Review Areas

- The first installed service exited before either write. A shell read
  returned one byte on these kernel files. The corrected service uses a
  fixed absolute executable and the same two paths to read full values.
  The original reader failed the read-only regression on this workstation.
  The new reader passed it and preserved both nonzero test settings.
  The service conditions, sandbox, network and zero-only policy remain intact.

- Identity and secrets. The unchanged standalone build serves loopback
  only. Longer idle reuse grants no authority. The caller must still pass
  the existing session and authorization checks on each request. No
  credential moves to the client. Exposure to idle sockets remains bounded
  by the 65-second timeout and existing service memory controls.
- Delivery and runtime. The host role requires explicit opt-in. A system
  path unit observes the local Docker socket. Its one-shot service checks
  WSL, the Desktop directory and socket type. Root owns both units.
  Two fixed kernel default values can replace zeros only. No process
  accepts a caller-supplied filename, command or setting. There is no
  Docker command, externally available listener, user privilege grant or
  AI action. Only provision from reviewed source in a trusted workstation.
- The settings affect the shared kernel. An intentional zero would be
  overwritten. Limit the opt-in to hosts where this is appropriate. Monitor
  latency and allocation warnings. Socket replacement without an observed
  event, or a reset after attachment, can leave memory protection disabled.
- The pre-install trial reused one TCP connection for six live requests
  across five 15-second gaps on Windows and WSL. Tests for the watcher
  used a disposable socket. The stage and prod handovers preserved the
  original internal addresses and the paused deployments. Cold startup
  and running monitoring endpoints require separate confirmation.

## Decision

Approved for this exact operator-local composition and the optional WSL
check. No managed rollout, trust expansion or AI delegation is authorized.
Require current activation and host readback. Disable the watcher and
restore previous operator settings if it introduces regressions. Restore
the previous reviewed Platform and Security revisions together.
