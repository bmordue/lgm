# Outstanding Tasks

This checklist replaces the old **beads** (`bd`) issue tracker, which has been removed from the project. It lists the work that was previously tracked as beads, reconciled against the current codebase.

## Outstanding

- [ ] **Improve actor visibility information** — Potentially redact information for enemy actors if they are not fully identified (`api/service/Visibility.ts:285`).
- [ ] **Improve Draw utility function** — `Draw.ts` needs more work to be useful and more general (`api/utils/Draw.ts:95`).
- [ ] **Create combat system tests** — Unit tests exist for range validation and damage math (`api/test/RangeValidation.test.ts`, `api/test/CombatMath.test.ts`); a full combat integration test is still outstanding.
- [ ] **Expand E2E test coverage** — Extend the end-to-end scenarios beyond the current `api/test/e2e.test.ts`.

## Completed

- [x] Define weapon types and range characteristics
- [x] Implement weapon range validation logic
- [x] Define damage calculation factors
- [x] Implement damage calculation formulas
- [x] Integrate combat mechanics into game loop
- [x] Add combat-related unit actions
- [x] Implement database integration
- [x] Add WebSocket support for real-time updates
- [x] Fix game list refresh and add live game state updates
- [x] Standardize API response formats
- [x] Replace actor placement algorithm
- [x] Add API endpoint for player-specific world state
- [x] Add actor indication to hex grid
- [x] Standardize error handling patterns
- [x] Add Vue component tests
- [x] Enhance authentication and user management — superseded by upstream Authelia/reverse-proxy authentication (see `docs/auth.md`)
