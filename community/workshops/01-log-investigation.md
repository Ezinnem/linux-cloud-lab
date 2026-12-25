# Workshop 01 — Investigate an application log

**Linux Support Lab Africa · 30-minute beginner workshop · facilitator worksheet**

Status: practice material, not a report of a workshop delivered. This example uses a fictional application log. No participant attendance, feedback or results are claimed.

## Learning objective
By the end of the session, a learner should be able to isolate a line in a log, examine its context and distinguish a symptom from a confirmed cause.

## 1. Set up a safe example (5 minutes)
Use a new practice directory. These commands create an isolated folder and a sample file. No administrator privileges are required. The redirection symbol `>` would overwrite a file if the name already existed; the fresh temporary folder prevents that here.

```bash
lab_dir=$(mktemp -d)
cd "$lab_dir"
printf '%s\n' 'INFO application started' 'ERROR sample connection failure' 'INFO retry succeeded' > app.log
cat app.log
```

Never copy real customer logs, credentials or identifying production records into a public lab.

## 2. Filter and inspect (10 minutes)

```bash
grep -n 'ERROR' app.log
grep -n -C 1 'ERROR' app.log
```

Expected output for the second command:

```text
1-INFO application started
2:ERROR sample connection failure
3-INFO retry succeeded
```

The colon marks the matching line. Hyphens separate surrounding context lines. The later message about a successful retry is evidence of a retry, not proof of the reason the first connection failed. Both grep commands are read-only. The example output was checked using GNU grep 3.11.

## 3. Discussion (10 minutes)

- What symptom is actually shown?
- Which line records the error? What happens next?
- What facts are still missing before anyone can identify a root cause?
- What would you ask the application owner to verify?
- How could you check whether the retry genuinely restored the service?

## 4. Learner checkpoint (5 minutes)

Ask each learner to provide their own output and plain-language answers, using only fictional data. Use the following structure:

| Item | Learner response |
| --- | --- |
| Symptom | |
| Evidence and line number | |
| Unknowns or hypotheses | |
| Proposed safe next check | |
| How to verify the result | |

Record actual feedback or attendance only after the workshop takes place and with appropriate consent. Do not include names, screenshots or contact information without permission.

## References
- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
- [GNU Coreutils mktemp invocation](https://www.gnu.org/software/coreutils/manual/coreutils.html#mktemp-invocation)
- [Linux fundamentals lab report](../../labs/2026-12-22-linux-fundamentals.md)
- [Lab report template](../../templates/lab-report.md)
