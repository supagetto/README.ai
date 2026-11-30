---
name: creating-handoffs
description: 'Use when the user says "create a handoff" or "write a handoff".'
user-invocable: false
---

1. If the user passed arguments, treat them as a description of what the next session will focus on and use that to shape the document.

2. Write a handoff document summarising the current conversation so a fresh agent can continue the work. Write it so it stands alone: capture the context directly in it, rather than requiring the reader to open other artifacts (briefs, plans, issues, commits, diffs). Redact any sensitive information such as API keys, passwords, or personally identifiable information.

   Run `git status` first so the State section matches the repository now. Use this exact template, so every handoff has the same sections. Write "None" in a section that has nothing to say.

   ```markdown
   # Handoff: <one-line task>
   Repo: <absolute path> · branch `<branch>`

   ## Goal
   What the work is for and what "done" looks like.

   ## State
   What is done, what is half-done, and which uncommitted files belong to this work. Mark anything not checked as (unverified).

   ## Decisions and ruled out
   What was chosen and why. What was tried or rejected and why. Traps.

   ## Next steps
   1. One action each, specific enough to start cold (file:line, command). Put a check first if there is one.

   ## Suggested skills
   - <skill>: when to use it.
   ```

3. Save the file following the conventions in the using-workbench skill.

Done when a fresh agent could continue the work using only this file.
