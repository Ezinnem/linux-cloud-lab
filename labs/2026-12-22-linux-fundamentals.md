# Lab 01 — Linux command line and basic diagnostics

**Date:** 22 December 2026  
**Status:** Practical commands completed; results reviewed from terminal output.

## Objective

Create an isolated practice directory, generate and inspect a sample application log, restrict file permissions, and inspect system resources on Ubuntu. This exercise uses synthetic log messages, not a real customer or production incident.

## Procedure and observed results

| Command | Purpose | Observed result |
| --- | --- | --- |
| `pwd` | Identify the current directory | Started in the home directory |
| `mkdir -p "$HOME/linux-labs/day01"` and `cd "$HOME/linux-labs/day01"` | Create and enter a dedicated practice directory | Directory created and entered |
| `printf 'INFO application started\nERROR sample connection failure\nINFO retry succeeded\n' > app.log` | Generate a synthetic three-line application log (equivalent command) | File created; 78 bytes |
| `ls -l` and `cat app.log` | Inspect file metadata and content | All three expected lines present |
| `grep 'ERROR' app.log` | Filter for error entries | Returned only the sample connection failure |
| `chmod 640 app.log` followed by `ls -l app.log` | Restrict access and verify changes | Permissions changed to `-rw-r-----` |
| `free -h` | Inspect memory and swap | 15 GiB RAM, 1.8 GiB available; 3.6 GiB swap used |
| `df -h` | Inspect filesystem capacity | Root filesystem 76% used; home filesystem 78% used |

## Troubleshooting observation

The first attempt to enter the multi-line `printf` command resulted in a continuation prompt because its quoted string was incomplete. The command was cancelled with Ctrl+C, then entered again with a closing quote and output redirection. The resulting file was verified with `cat`.

```text
INFO application started
ERROR sample connection failure
INFO retry succeeded
```

```text
$ grep 'ERROR' app.log
ERROR sample connection failure
```

## Interpretation

- `640` grants the owner read/write, the group read-only access, and others no access.
- The sample error shows how log filtering can narrow an investigation. It does not establish a real connection failure or its root cause.
- Low available RAM could justify further investigation if the system is slow. A single snapshot, or swap usage alone, does not prove an active memory problem.
- Filesystem utilization is worth monitoring; these readings alone do not show a full disk.

## Verification and next step

All practical commands were observed in the terminal screenshot. The initial input error was recovered and the final file permissions were verified. Next: inspect processes and resource usage with `ps`, `top`, and `uptime` and distinguish symptoms from causes.

*Documentation prepared from observed learner output with assistant support; personal usernames and machine paths have been omitted.*
