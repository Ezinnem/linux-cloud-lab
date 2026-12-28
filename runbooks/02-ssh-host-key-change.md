# Runbook 02 — Investigate an unexpected SSH server host key

**Status:** Assistant-prepared learning resource, checked against OpenSSH documentation and tested locally using synthetic keys on 28 December 2026. Not a report of Ezinne’s own completed exercise or a production incident.

## Symptom

The SSH client warns that a previously known server now presents a different host key. This can follow an authorized key rotation or server replacement, but also a wrong destination or an interception attempt. Treat the identity change as unresolved until independently verified.

## Safe troubleshooting sequence

1. Stop the connection rather than overriding the warning. Do not disable host-key checking or delete the saved key just to continue.
2. Record the hostname, port, time, warning and fingerprint, sanitizing internal names and any credentials before sharing.
3. Inspect the recorded host identity in the appropriate known-hosts file using `ssh-keygen -F HOST -f FILE`. A nonstandard port may need `[HOST]:PORT`. This lookup does not change the file.
4. Obtain the expected current public host-key fingerprint through a trusted independent channel, such as the authorized system administrator’s console. On an authorized server, an administrator can use `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` for that key type. Confirm the hostname, port, key type and fingerprint algorithm.
5. If verified as a legitimate change, follow the approved procedure to update the trust record and recheck the fingerprint before connecting. If the fingerprint does not match or the change is unexplained, escalate to security/operations. Never transmit a private key.

## Offline practice: two fictional host fingerprints

This example writes **only into a new temporary directory**. It does not connect to any server, edit SSH configuration or touch your real `known_hosts`. OpenSSH client and `ssh-keygen` are needed. The two unprotected private keys are disposable test material, never credentials for a real system. Do not upload them, reuse them, or share screenshots of key contents.

```bash
lab=$(mktemp -d /tmp/ssh-trust-lab.XXXXXX)
ssh-keygen -q -t ed25519 -N '' -C 'fictional-lab-old' -f "$lab/old"
ssh-keygen -q -t ed25519 -N '' -C 'fictional-lab-new' -f "$lab/new"
printf 'demo.invalid %s\n' "$(cat "$lab/old.pub")" > "$lab/known_hosts"
ssh-keygen -F demo.invalid -f "$lab/known_hosts"
ssh-keygen -lf "$lab/old.pub"
ssh-keygen -lf "$lab/new.pub"
```

Expected: the lookup returns the fictional host record and the public-key fingerprints differ. Values are random per run. The exercise is a simplified model of identity change, not a demonstration of an actual network interception. Stop on errors. Leave the isolated directory untouched until you have reviewed its contents; remove the disposable material through your normal safe local cleanup process.

## Verification and escalation

- Can you explain the difference between a host key and a user authentication key?
- What fact is still missing before trusting the new fingerprint? (An independent verified identity.)
- Was the real trust store untouched? Did the lab contact a server? (Expected: yes, no.)
- If a real host key changes unexpectedly, do not log in until the responsible team validates it.

**Dot’s offline validation:** OpenSSH 10.0p2, temporary synthetic keys created, lookup found the fictional entry, calculated SHA256 fingerprints differed; no network connection or real SSH state modified. The candidate’s own practice remains pending.

## Official references

- [OpenSSH ssh manual: verifying host keys](https://man.openbsd.org/ssh.1#VERIFYING_HOST_KEYS)
- [OpenSSH ssh_config: StrictHostKeyChecking](https://man.openbsd.org/ssh_config#StrictHostKeyChecking)
- [OpenSSH ssh-keygen manual](https://man.openbsd.org/ssh-keygen.1)
