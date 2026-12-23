# Lab 02 — Investigating Linux processes and resource usage

**Date:** 23 December 2026  
**Status:** Practical commands completed and terminal results reviewed.

## Objective

Investigate whether a Linux workstation is experiencing CPU saturation, memory pressure, active swapping or a full filesystem. Use read-only diagnostic commands and distinguish measured evidence from possible causes. This was a local practice investigation, not a production incident.

## Commands and findings

| Command | Observed evidence |
| --- | --- |
| `uptime` | Uptime 23h 08m; 1-, 5-, 15-minute load averages 0.60, 0.31, 0.21 |
| `free -h` | 15 GiB total RAM, 12 GiB used, 732 MiB free, 2.3 GiB available; 3.2 GiB of 30 GiB swap used |
| `df -h / "$HOME"` | Root: 76% used, 44 GiB available. Home: 78% used, 152 GiB available |
| `ps -eo pid,comm,%cpu,%mem --sort=-%mem \| head -n 11` | Chrome processes accounted for most of the top ten; the two largest were 6.2% and 5.3% RAM. GNOME Software was 3.9% |
| `ps -eo pid,comm,%cpu,%mem --sort=-%cpu \| head -n 11` | The unattended-upgrade process led at 7.0% CPU; two Chrome processes followed at 2.9% and 2.0% |
| `vmstat 1 5` | After the first cumulative row, all four interval readings showed zero swap-in and swap-out, CPU 95–96% idle, and zero I/O wait |
| `top` | Later live sample: 98.6% CPU idle, 0.1% I/O wait; 481 tasks, 1 running, 480 sleeping, 0 stopped, 0 zombies. Top Chrome processes included 5.9% and 5.4% memory; Chrome and GNOME Shell led visible CPU usage |

## Comparison with Lab 01

| Metric | 22 Dec | 23 Dec |
| --- | --- | --- |
| Available RAM | 1.8 GiB | 2.3 GiB |
| Swap used | 3.6 GiB | 3.2 GiB |
| Root disk used | 76% | 76% |
| Home disk used | 78% | 78% |

Available RAM increased and swap use decreased compared with the previous sample. Disk utilization remained unchanged to the displayed precision.

## Diagnostic interpretation

- CPU did not appear saturated during the sampled period.
- Chrome is a prominent memory consumer. Individual process memory values are not exact unique memory usage because processes may share pages.
- Available memory is more informative than the free-memory column alone when assessing Linux memory headroom. Existing swap usage does not demonstrate active swapping; the recent interval readings showed none.
- Filesystem capacity needs monitoring, but neither filesystem was full.
- `ps` reports CPU utilization over process lifetimes; `top` reports the current sampling interval. This explains why different processes lead the two lists.
- Low I/O wait and short samples do not exclude intermittent issues. For an actual slowdown, gather additional measurements while the symptom occurs and reproduce the affected application workflow.

## Conclusion and next action

There was no evidence of an immediate CPU or active swapping bottleneck in the supplied samples. Do not terminate processes or change system settings solely on these readings.

Next practice: investigate synthetic application log messages, correlate events in time, and separate symptoms from causes.

*Documented with assistant support from actual terminal screenshots. Machine identifiers, usernames, process IDs, private applications and raw screenshots are omitted. No real incident or remediation is claimed.*
