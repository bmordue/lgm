# Agent Instructions

Outstanding work is tracked in a simple Markdown checklist at [`docs/TASKS.md`](docs/TASKS.md).

## Before You Start

- Review [`docs/TASKS.md`](docs/TASKS.md) and pick an unchecked task.
- Mark it as in progress by note in your working context (do not check it off until the work and its quality gates are complete).
- When a task is finished, check it off in `docs/TASKS.md` and add any follow-up work as new unchecked items.

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File remaining work** - Add unchecked items to `docs/TASKS.md` for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update the checklist** - Check off finished work, leave in-progress items unchecked
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- ALWAYS commit after making a requested change - do not wait to be asked
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
