---
name: remote-server-patch-workflow
description: Change code on a server you cannot reach directly
---

# Change code on a server you cannot reach directly

## Verify the live baseline before you write a change

- Ask the user to show the current server file with grep or cat output before you write a patch or a sed command for that file.

- Compare the server output with your local copy and treat any difference as a stale baseline.

- Regenerate the patch from the current server state when the server file differs and never send a patch that includes a hunk the server already has.

- Treat a recorded decision as undone until the server file or the live check shows the change.

- Ask the user to confirm the exact file path and the exact line content before a large edit.

## Make edits that survive shifting lines

- Prefer an anchored replace that matches the exact surrounding text over a line number range.

- Never delete a block by line numbers alone because each delete shifts the lines below it.

- Re-run grep on the file after each edit and read the surrounding lines before the next edit.

- Send one change per command and one command per message so the user can paste and verify each step in order.

- Send a full file copy when a patch fails twice or when new files must be added, and name each file the user must copy.

## Stop trial fixes and trace with runtime evidence

- Stop after two failed fixes on the same symptom and switch to a full chain trace before you try a third fix.

- Test each hypothesis with a runtime check such as a row count, a log line, a direct query, or a live API response.

- Never claim a root cause from reading code alone when a runtime check contradicts that reading.

- Check the file inside the running container when the host file and the running behavior disagree, and check whether the rebuild actually rebuilt.

- Check timestamps on error records and read only the recent ones when you judge whether a fix worked.

## Verify before you claim the change works

- Run a grep count for the old string and the new string across every file the rename or edit should touch, including locale files and navigation files.

- Run a live check such as a curl response or a page load and read the result before you report success.

- Ask the user to confirm with a screenshot or a fresh load when you cannot load the page yourself.

- Treat a user screenshot that contradicts your claim as the truth and fix the miss before you claim completion again.

- Record the lesson with the cause and the check that would have caught it after the task ends.

## Run SQL on the server

- Send the user one exact `psql` command to run instead of raw SQL for them to paste into bash. Pasted SQL breaks the shell.

- Feed a SQL file through stdin from the host with `<` instead of passing a host path to `psql -f`. A `-f` path resolves inside the database container, which cannot see host files such as `~/example-project`.

- Confirm the file exists on the host with `ls` when `-f` reports no such file. Then use the stdin form or copy the file into the container with `docker cp` before using `-f`.

- Read the `psql` result line such as `INSERT 0 8` before you report success. A silent or errored run is not done until the result line confirms it.


## Alternatives for better results

- Use a full file copy instead of a patch when the file has drifted far from your copy or when several hunks already applied.

- Split a large rename into a long string pass first and a bare string pass second so short forms do not hide inside longer ones.

- Keep a change small and rebuild one service at a time so a failure points to the service you just changed.
