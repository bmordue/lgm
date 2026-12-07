# Agent Instructions

LGM is a turn-based strategy game with a TypeScript/Express API and a Vue 3
client.
Use the Nix shell for a consistent Node.js 24 environment.
Outstanding work is tracked in **Vikunja** (self-hosted):
- **Project**: https://vik.06032307.xyz/projects/4
- All tasks from `docs/TASKS.md` and `ROADMAP.md` are migrated there with labels

## Sources of Truth

- [README.md](README.md) — setup and high-level overview.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — system design and technical debt.
- [ROADMAP.md](ROADMAP.md) — the backlog and current priorities.
- [api/spec/api.yml](api/spec/api.yml) — authoritative API contract.
- [CLAUDE.md](CLAUDE.md) — detailed commands, services, and conventions.

Do not add another architecture review or task-tracking document. Update the
existing files instead.

## Task Tracking

**Vikunja is now the single source of truth for tasks.**
- Project: https://vik.06032307.xyz/projects/4
- Use the Kanban board (Backlog → In Progress → Done)
- Filter by labels: `area:*`, `priority:*`, `type:*`
- `ROADMAP.md` remains as a high-level priority document
- `docs/TASKS.md` is now a pointer file with historical reference

**Workflow:**
1. Pick a task from the Vikunja Kanban board (Backlog column)
2. Move it to In Progress
3. When finished, move to Done and update any related documentation
4. Add newly discovered work as new tasks in Vikunja with appropriate labels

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
