# GitHub Audit Log

Public, human-readable notes for the open-source fixes I submit. Each entry links the issue, the PR, the root cause, and the checks I ran.

## 2026-12-31

### CollabSpace #140 — cache GitHub star count in TopBar
- Issue: [#136](https://github.com/piyusshhjangid/CollabSpace/issues/136)
- PR: [#140](https://github.com/piyusshhjangid/CollabSpace/pull/140)
- Branch: `fix/cache-github-stars` → `develop`
- Root cause: `TopBar` called `api.github.com` on every mount with no cache, burning the unauthenticated 60 req/h limit.
- Fix: `sessionStorage` TTL cache (15 min) with 5 min backoff on 403/429 and defensive parsing for missing/corrupt storage.
- Checks: `npm test -- --run` (19 files / 107 tests), `npm run lint`, `npm run build`.

### amux #56 — idempotent daemon start on non-macOS
- Issue: [#54](https://github.com/study8677/amux/issues/54)
- PR: [#56](https://github.com/study8677/amux/pull/56)
- Branch: `fix/idempotent-daemon-start` → `main`
- Root cause: the CLI cached the old PID before stopping the daemon; on non-macOS a repeated start could stop the old process and miss the replacement while polling health.
- Fix: extracted `startDaemon()` with a clear stop → wait → spawn → heartbeat sequence; shutdown timeout fails before spawning a duplicate; macOS service path preserved.
- Checks: `npm test -- test/daemon-start.test.ts` (7 passed), `npm run typecheck`, `npm run build`.

### decimal-labs/agentversion #8 — print snapshot ID on validate
- Issue: [#4](https://github.com/decimal-labs/agentversion/issues/4)
- PR: [#8](https://github.com/decimal-labs/agentversion/pull/8)
- Branch: `fix/dataset-validate-id` → `main`
- Root cause: `dataset validate` looked up `{kind}_id`; for `dataset_snapshot` the model field is `snapshot_id`, so it fell back to `ok`.
- Fix: explicit kind → ID field map for task/episode/step/dataset_snapshot; test asserts the actual ID is printed.
- Checks: `pytest` (478 passed, 93.34% coverage), `ruff check .`, `mypy agentversion`.

## Notes
- All PRs above are open at the time of writing; this log is updated as they are reviewed or merged.
