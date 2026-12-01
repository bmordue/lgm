# Agent Instructions

LGM is a turn-based strategy game with a TypeScript/Express API and a Vue 3
client.
Use the Nix shell for a consistent Node.js 24 environment.
Outstanding work is tracked in a simple Markdown checklist at [`docs/TASKS.md`](docs/TASKS.md).

## Sources of Truth

- [README.md](README.md) — setup and high-level overview.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — system design and technical debt.
- [ROADMAP.md](ROADMAP.md) — the backlog and current priorities.
- [api/spec/api.yml](api/spec/api.yml) — authoritative API contract.
- [CLAUDE.md](CLAUDE.md) — detailed commands, services, and conventions.

Do not add another architecture review or task-tracking document. Update the
existing files instead.

## Task Tracking

[ROADMAP.md](ROADMAP.md) is the single backlog. Move completed work to its
`Shipped` section and add newly discovered work under `Next` or `Later`. Do not
introduce a separate issue tracker or generated task files.

- Review [`docs/TASKS.md`](docs/TASKS.md) and pick an unchecked task.
- Mark it as in progress by note in your working context (do not check it off until the work and its quality gates are complete).
- When a task is finished, check it off in `docs/TASKS.md` and add any follow-up work as new unchecked items.

## Development Environment

The project expects the Nix shell, which provides Node.js 24, npm, git, curl, and
jq:


```bash
nix-shell
startup-servers      # install dependencies, build API, start API + client

# Or manually
install-deps
start-api
start-client
```

The shell creates a legacy `lib -> api` symlink; the client uses
`@lgm/shared-types` and does not require it.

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
- ALWAYS commit and push after completing a task - do not wait to be asked
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
