---
description: Audit a file, a folder or the whole project and report problems. Read-only.
agent: code_reviewer
subagent: true
---

Audit this project and report the problems you find. Do not change any file.

Request: $ARGUMENTS

- Target: the file or folder named in the request. If there is none, the whole project, without `.agents/`, `.git/` and `node_modules/`.
- Focus: security, interface, patterns, accessibility or performance, as named in the request, in any language. Report only findings of that focus. If no focus is named, do a general audit.
- Report at most 10 findings, the most serious first. Use this format instead of your usual answer format, one line per finding: severity (high, medium or low), file and line, the problem, and the proposed fix.
- If the project is large, audit the main files and list the ones you skipped.
- Write the report in Catalan.