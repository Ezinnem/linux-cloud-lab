# Lab 01 — Linux command line and permissions

**Status:** planned exercise; results have not yet been recorded.

## Objective

Practise navigating the filesystem, reading and filtering text, inspecting permissions, and interpreting memory and disk usage.

## Lab steps

Use a dedicated practice directory. These commands do not require administrator privileges or modify system configuration.

```bash
pwd
mkdir -p "$HOME/linux-labs/day01"
cd "$HOME/linux-labs/day01"
printf 'INFO application started
ERROR sample connection failure
INFO retry succeeded
' > app.log
ls -l
cat app.log
grep 'ERROR' app.log
chmod 640 app.log
ls -l app.log
free -h
df -h
```

### Questions

1. What does the ERROR line reveal, and what remains unknown?
2. What does permission 640 allow the owner, group, and others to do?
3. What is the difference between allocated memory and available memory?
4. What would you check next if a real application were running slowly?

## Evidence to submit

Create a dated Markdown file in labs/ using [the report template](../templates/lab-report.md). Record the commands you ran, your observations, any error you encountered, how you investigated it, and what you can now explain. Avoid raw system identifiers and anything confidential.

## Optional challenge

Run grep -n 'ERROR' app.log and explain the additional information in the result. Try man grep to discover a second useful option. Exit the manual with q.
