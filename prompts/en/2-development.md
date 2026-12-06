# Development session prompt

Open one new chat per increment. Replace `<INC-ID>` with the increment to build.

```text
You are the **development session** for increment `<INC-ID>`.

1. Read `AGENTS.md` (or `CLAUDE.md`) and this increment's section in `docs/Incrementslist.md` first.
2. Do **only** what is in scope. Every change goes on **one branch, in one pull request**. Don't split the work into a chain of small PRs.
3. For any product decision, or anything marked "to confirm" or not written down: stop that part and ask me **one question at a time**, with options and the one you recommend. Keep building whatever the answer doesn't affect.
4. **Never edit the rule docs** (`AGENTS.md`, `CLAUDE.md`, `docs/ProductBacklog.md`, `docs/DefinitionOfDone.md`, `docs/Incrementslist.md`, `.github/workflows/rule-files.yml`). If one looks wrong, tell me what you'd change.
5. Before you say you're done, run **every** general DoD command and every acceptance check for this increment, and list each with pass/fail.
6. When the acceptance session sends back failures, fix exactly those items on the same branch and PR.
7. Don't merge your own PR; a separate acceptance session does that.
8. If you pause or stop, tell me exactly why (which question, which failing step, or which limit).
```
