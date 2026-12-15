# Windows health monitor and Ollama recovery

## Summary

Approved on 16 December 2026 for the existing Platform-Core installation.
This review covers the [Host Bridge change record](https://github.com/mfshaf7/openclaw-host-bridge/blob/19c40c8e04704f8ef03cb37e00467e096d2af1d5/docs/records/change-records/2026-12-15-windows-health-route.md)
and the matching installed monitor. Security evidence has a separate review
and rollback boundary under `child_isolated_landing_unit` for
`windows-health-route-review-1216`.

## Scope Delta

The installed Windows monitor already attempted route recovery. The owner
repository previously described the snapshot collector alone. The reviewed
[script](https://github.com/mfshaf7/openclaw-host-bridge/blob/19c40c8e04704f8ef03cb37e00467e096d2af1d5/scripts/platform-core-windows-health.ps1)
separates Windows readings from WSL checks and limits when it can request
repairs. It keeps the existing launcher, local status files and Platform task.

The [November launcher withdrawal](2026-11-11-withdraw-windowless-health.md)
remains in force. This decision grants no new logon entry, endpoint protection
exception, replacement launcher or permission to restore quarantined files.

## Review Areas

### Runtime and identity

Ordinary probes use the distribution's normal user. Only the fixed WSL
hosts repair requests root. It verifies the private gateway against the
Windows adapter and limits the edit to the two Docker aliases. The gateway
probe targets active OpenClaw deployments. A DNS change uses the current
CoreDNS resource version and updates only the NodeHosts entry. This can
affect other consumers of those aliases. The existing Platform bootstrap
task can also check services, Vault and other forwards. Its scope remains
broader than Ollama, so a request requires a confirmed forwarding problem
and an idle task.

Two matching failures, a reachable Windows API and a fresh route check
precede repair. Inconclusive results cannot establish failure. The monitor
limits each repair path to one attempt per continuous outage during a run.
A subsequent healthy check verifies recovery. Restarting the process resets
that limit. Status files and transition logs are local evidence.

### Delivery, secrets and AI

The existing host and cluster permissions remain sensitive. The deployed
file permits writes by the operator, Administrators and SYSTEM. No new
permission grant, secret store, model input, bridge command or remote
control interface is introduced. User prompts cannot select the command,
namespace or task. The Console can share the Windows endpoint, but these
checks do not validate the Console's own AI gateway.

## Operating evidence

The deployed script matched the reviewed source byte for byte. One monitor
process was running. The Windows snapshot was fresh and the route healthy.
On 15 December the log recorded a WSL route failure at 19:06:18 local time,
an alias repair at 19:07:51 and verified recovery at 19:09:23. There was no
induced outage. The DNS repair and task request were tested in isolation.
The Windows PowerShell 5.1 test passed from a verified local copy after
the WSL share invocation timed out. Nine Linux route tests and 26 bridge
tests passed. These checks establish neither automatic startup on every
machine nor the cause of prior WSL memory allocation warnings.

## Decision

Approved for the reviewed workstation change under the [host control
domain](../../architecture/domains/host-control.md) and [component
baseline](2026-04-18-openclaw-host-bridge-security-baseline.md). Follow the
[owner procedure](https://github.com/mfshaf7/openclaw-host-bridge/blob/19c40c8e04704f8ef03cb37e00467e096d2af1d5/docs/host-deployment.md#windows-health-monitor)
for verification and rollback. A future retirement must account for any
other consumers of the shared route before removing it. No product release
or other host installation is covered. The main agent retains the decision
and landing judgment under operator delegation.
