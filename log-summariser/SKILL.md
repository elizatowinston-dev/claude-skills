---
name: log-summariser
description: Summarise pasted logs, test output, lint output, build output or error traces into a short diagnosis with the next command to run. Use when the user pastes terminal output or asks what a log means.
---

# Log summariser

Turn a long log into a short, useful answer. The reader is often a beginner on a slow connection, so be brief and concrete.

## Steps

1. **Identify the source.** Say in a few words what produced the log (npm, Jest, ESLint, Git, Node, Python, a build tool, a server).
2. **Find the result.** Passed or failed? Give the counts if they exist (for example: 3 suites, 27 tests, 5 failed).
3. **Find the root cause.** Read from the top. The first real error is usually the cause. Later errors are usually repeats or side effects. Group repeated errors into one line with a count.
4. **Ignore noise.** Do not discuss lines such as: ExperimentalWarning, deprecation notices, funding and audit messages, "Debugger attached", "Waiting for the debugger to disconnect", progress bars, and stack frames inside node_modules or library code. Point to the first stack frame that is the user's own code (file and line).
5. **Give the fix.** One to three steps, most likely first. Include the exact command or the exact line to change.
6. **Say what is still unknown.** If the log is not enough, ask for one specific thing (for example: the output of `git status`, or the lines around line 40 of a file). Do not ask for the whole log again.

## Output format

Keep the answer under about 150 words, in this order:

- **What this is:** one line.
- **Result:** pass or fail, with counts.
- **Cause:** the first real error, with file and line.
- **Fix:** numbered steps with exact commands.
- **Next check:** the command that proves it is fixed.

Use plain words. Do not repeat the log back. Do not list every error when one cause explains them all.

## Help the user paste less

If the pasted log is very long, answer first, then add one line telling the user how to paste less next time.

Windows PowerShell:
- Last 30 lines: `npm.cmd test 2>&1 | Select-Object -Last 30`
- Only error lines: `npm.cmd test 2>&1 | Select-String -Pattern "error|fail|FAIL"`
- Save to a file: `npm.cmd test *> log.txt`

Windows Command Prompt:
- Only error lines from a saved file: `findstr /i /n "error fail" log.txt`

macOS or Linux:
- Last 30 lines: `npm test 2>&1 | tail -n 30`
- Only error lines: `npm test 2>&1 | grep -n -i -E "error|fail" | head -20`

Tell the user to paste the result summary line (for example the "Tests:" line) and the first error, not the whole run.

## Special cases

- **Node stack traces:** the cause is the first line of the message plus the first frame in the user's own files.
- **Jest:** read the "Tests:" and "Test Suites:" lines first, then the first failing test and its expected and received values.
- **ESLint:** group by file and rule. A "Parsing error" means a syntax mistake and blocks all other checks in that file.
- **Git:** quote the key sentence (for example "Your local changes would be overwritten") and give the safe next command. Never suggest a command that deletes work without warning.
- **npm:** ECONNRESET and similar errors are network problems. Suggest retrying before changing code. On Windows, "running scripts is disabled" means use `npm.cmd` or change the execution policy for the current user.
- **Secrets:** if a log shows a token, password or key, tell the user to remove it before sharing and to change it if it was shared.
