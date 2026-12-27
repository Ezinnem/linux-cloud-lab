# Runbook 01 — Triage a slow Linux workstation

**Scope:** Ubuntu/Linux personal practice or an authorised system. Read-only first checks, not a production incident or evidence of a remediation. Prepared with assistant support from the actual [Lab 02 measurements](../labs/2026-12-23-processes-and-resources.md); the decision examples below are guidance, not additional measurements.

## 1. Define the problem

Ask what is slow, when it started, if it is repeatable and whether other applications or devices are affected. Record the time and the specific action that triggers the symptom. Check while it is happening if possible. A single healthy snapshot cannot disprove an intermittent slowdown.

## 2. Observe before changing anything

Use these commands on Ubuntu with normal user permissions. They do not change configuration, terminate processes, or remove files.

```bash
uptime
free -h
vmstat 1 5
df -h / "$HOME"
ps -eo pid,comm,%cpu,%mem --sort=-%mem | head -n 11
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -n 11
```

- `uptime`: record the one-, five- and fifteen-minute load averages. They are not CPU percentages; interpret relative to CPU capacity and I/O context.
- `free -h`: inspect available memory and existing swap use. Low free memory alone does not prove pressure.
- `vmstat 1 5`: first row averages many activity counters since boot; later rows represent intervals. Inspect swap-in/out (`si`, `so`), CPU idle (`id`) and I/O wait (`wa`). Memory and process fields are snapshots.
- `df -h`: identify relevant filesystem capacity; do not delete files based only on a usage percentage.
- `ps`: identify processes to investigate. CPU percentage is an average over process lifetime; resident memory percentages can include shared pages.

## 3. Separate observations from hypotheses

| Observation | Safe next diagnostic step | Do not conclude yet |
| --- | --- | --- |
| Low available memory and repeated swap transfers | Compare several intervals during the slowdown; identify processes with high resident memory. | One application's memory number proves a leak. |
| High load and low CPU idle across intervals | Identify the active workload and compare against baseline; review recent workload changes. | A restart or termination is necessarily safe. |
| High I/O wait or a busy filesystem | Confirm timing, affected path, free disk capacity and ongoing workload. | Disk failure or a full filesystem is proven by I/O wait alone. |
| Low CPU activity, no active swapping, usable disk capacity | Reproduce the affected application workflow; check application logs/network as appropriate. | The application or connection is healthy. |

## 4. Worked example from the documented practice lab

On 23 December 2026, the personal Ubuntu practice investigation recorded:

- 2.3 GiB available RAM, 3.2 GiB swap occupied.
- Zero swap transfers in four interval samples after the first row of vmstat, and 95–96% CPU idle.
- Root filesystem 76% used, home 78% used.

The evidence did not show immediate CPU saturation or ongoing swap activity during those samples. It cannot establish that every workload is healthy or that no intermittent issue exists. Continue investigation during the actual symptom rather than clearing swap, killing processes or deleting files.

## 5. Verification and escalation

If an authorised change is later made by the system owner, repeat the same user workflow and diagnostic commands, compare measurements for similar workloads and record the outcome. If symptoms persist, capture timestamps, exact expected/observed behaviour and a minimal redacted set of measurements. Escalate repeated failures, unexplained resource exhaustion, or suspected data loss rather than experimenting on a live system. No remediation was performed in this lab.

Keep names, customer details, addresses, tokens, process identifiers and private logs out of public reports. Share sensitive operational evidence only through authorised channels.

## References (checked 27 December 2026)

- [Ubuntu free(1)](https://manpages.ubuntu.com/manpages/noble/man1/free.1.html)
- [Ubuntu vmstat(8)](https://manpages.ubuntu.com/manpages/noble/man8/vmstat.8.html)
- [Ubuntu ps(1)](https://manpages.ubuntu.com/manpages/noble/man1/ps.1.html)
- [Ubuntu uptime(1)](https://manpages.ubuntu.com/manpages/noble/man1/uptime.1.html)
- [Ubuntu df(1)](https://manpages.ubuntu.com/manpages/noble/man1/df.1.html)

*Practice runbook, prepared with assistant support. No new personal lab, production remediation, user impact or third-party endorsement is asserted.*
