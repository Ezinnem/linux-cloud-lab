# Runbook 03 — Disk blocks or inodes?

**Status:** Assistant-prepared beginner practice resource, checked against the GNU Coreutils manual and tested using synthetic files on GNU Coreutils 9.7. No production incident or personal lab completion is claimed.

## Symptom

An application reports `No space left on device`, but disk-space checks show available capacity. A filesystem may have free data blocks but no free inodes. An inode stores file metadata; many distinct small files can exhaust inode capacity on filesystems with a limited inode pool.

## Read-only triage

Identify an existing, authorized directory on the filesystem where the application needs to create files. Replace the example path with that directory; do not run on a production system without permission.

```bash
df -h "$HOME"
df -i "$HOME"
```

- `df -h` shows available and used block capacity with readable units.
- `df -i` shows inode counts where supported. Check the same path for both commands.
- High block usage with inode headroom points to capacity; high inode usage with block headroom points to inode exhaustion. Both can be high.
- If neither is exhausted, investigate quotas, mount state, and the application's actual write path. Inode reporting depends on filesystem type.

To narrow the search, run GNU `du` in a modest authorized directory only (the example folder must exist):

```bash
du --inodes -x -d 1 "$HOME/linux-labs" | sort -n
```

The largest inode totals appear at the bottom. `-x` stays on one filesystem and `-d 1` limits displayed depth, but the command still traverses descendants. Avoid large or sensitive trees: read-only enumeration may be slow and reveal filenames. Permission errors can make totals incomplete.

## Small offline practice

Run the first line separately and stop if it fails. This creates only six empty files and two directories in a fresh temporary folder. No sudo, disk filling, mount changes or deletion.

```bash
lab=$(mktemp -d) && mkdir "$lab/cache" "$lab/uploads"
for i in 1 2 3 4 5; do touch "$lab/cache/item-$i"; done
touch "$lab/uploads/example"
df -h "$lab"
df -i "$lab"
du --inodes -x -d 1 "$lab" | sort -n
```

In the isolated GNU Coreutils 9.7 test, the inode counts were 2 for uploads, 6 for cache and 9 for the lab root (directories count too). Your overall filesystem usage will differ. This is not actual inode exhaustion; it demonstrates how counts identify a folder with many separate files.

## Remediation and verification

Do not run recursive deletion or clear unknown folders. Escalate the actual mount, block/inode figures, suspect directory, evidence of recent growth and retention requirements. Let the data owner decide on approved cleanup, retention or storage changes. After an authorized remedy, repeat both df checks and verify the application's normal write workflow without data loss.

## Learner checkpoint

Record your own block usage, inode usage, directory counts and a two-sentence interpretation. Explain why neither check alone proves the root cause. Use the [lab report template](../templates/lab-report.md); do not publish private machine details or another person's results.

## References
- [GNU Coreutils: df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)
- [GNU Coreutils: du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html)
- [GNU Coreutils: mktemp](https://www.gnu.org/software/coreutils/manual/html_node/mktemp-invocation.html)
