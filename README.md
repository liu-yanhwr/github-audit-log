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

### decimal-labs/skillevaluation #8 — warn when --runs is clamped
- Issue: [#6](https://github.com/decimal-labs/skillevaluation/issues/6)
- PR: [#8](https://github.com/decimal-labs/skillevaluation/pull/8)
- Branch: `fix/runs-cap-warning` → `main`
- Root cause: the CLI passed `--runs` to `run_suite`, which silently clamped it to 1–10.
- Fix: a CLI-side clamp check warns on stderr for values above 10 or below 1, using `_MAX_RUNS` from the orchestrator as the single source of truth; `--json` stdout stays valid.
- Checks: targeted tests 5 passed; full suite 586 passed (30 pre-existing Windows-unsupported failures); `ruff` passed.

### decimal-labs/decimalai-python #42 — add `--version` to skills pull
- Issue: [#9](https://github.com/decimal-labs/decimalai-python/issues/9)
- PR: [#42](https://github.com/decimal-labs/decimalai-python/pull/42)
- Branch: `feat/skills-pull-version` → `main`
- Root cause: `skills pull` always fetched the latest version; the registry client already supported a `version` query parameter.
- Fix: add `--version/-v` and pass it through to the registry bundle request; default behavior unchanged.
- Checks: 7 new tests passed; 197 passed in the skills_pm suite (1 pre-existing Windows newline failure); client tests 225 passed.

### ijaidev/gojent #182 — fail closed on invalid Anthropic ToolChoice
- Issue: [#169](https://github.com/ijaidev/gojent/issues/169)
- PR: [#182](https://github.com/ijaidev/gojent/pull/182)
- Branch: `fix/anthropic-tool-choice` → `main`
- Root cause: `convertTools` built a declared-tool name map but did not pass it to `convertToolChoice`, so an undeclared forced tool could reach the Messages API; unknown modes with no tools were silently dropped.
- Fix: pass the declared names map, reject undeclared forced names and unknown modes with `llm.ErrUnsupported`; add offline unit tests and changelog entry.
- Checks: `go test ./...`, `go test -race ./...`, `go vet ./...`, `go build ./...`, `gofmt` clean.

### study8677/PDFSpilit #16 — preview output PDF count for interval splits
- Issue: [#12](https://github.com/study8677/PDFSpilit/issues/12)
- PR: [#16](https://github.com/study8677/PDFSpilit/pull/16)
- Branch: `feat/interval-output-preview` → `main`
- Root cause: the interval split form asked for pages-per-file but did not show how many PDFs would be generated.
- Fix: add an accessible live preview that mirrors the backend grouping (`range(0, num_pages, interval)`), showing the file count and final file's page count; clear it on invalid input or mode switch.
- Checks: Node preview tests 12 passed; pytest template tests 7 passed.

### auditscan-sh/mcpproof #19 — give fixture tests a longer timeout
- Issue: [#18](https://github.com/auditscan-sh/mcpproof/issues/18)
- PR: [#19](https://github.com/auditscan-sh/mcpproof/pull/19)
- Branch: `fix/fixture-timeout` → `main`
- Root cause: fixture tests spawn a real interpreter, but used the 15s product default timeout; a cold `node.exe` launch on Windows could exceed it.
- Fix: `fetchFixture` now uses a 60s `fixtureTimeout`; `DefaultTimeout` is unchanged.
- Checks: `go test ./internal/mcpclient`, `go test ./...` passed.

### jordanrburger/session-bridge #94 — reject non-positive limits
- Issue: [#69](https://github.com/jordanrburger/session-bridge/issues/69)
- PR: [#94](https://github.com/jordanrburger/session-bridge/pull/94)
- Branch: `fix/antigravity-limit` → `main`
- Root cause: `list_antigravity_sessions(limit=...)` used Python negative slicing for `limit < 0` and returned an empty list for `limit == 0`, both exiting 0.
- Fix: validate `limit >= 1` at the top of the function and raise `ValueError("limit must be >= 1")`; add a regression test covering 0, negative values, and `limit=1`.
- Checks: focused test 1 passed; adapter tests 14 passed; full suite 211 passed / 10 skipped; privacy scan passed.

### stackshy/cloudemu #2375 — allow + and @ in OCI user names
- Issue: [#2336](https://github.com/stackshy/cloudemu/issues/2336)
- PR: [#2375](https://github.com/stackshy/cloudemu/pull/2375)
- Branch: `fix/oci-identity-user-name-chars` → `main`
- Root cause: `validateName` used the stricter compartment/group character set for users too, so `jane@example.com` was rejected with 400.
- Fix: allow `+` and `@` only for the user kind; keep the stricter set for compartments, groups, dynamic groups, and policies; add tests for accepted user names and rejected group names.
- Checks: targeted identity tests pass; identity/memstore/errors packages pass; build/vet/gofmt clean.

### jahnavi-s-it/Museum-of-Dead-Tech #6 — keyboard navigation in exhibit modal
- Issue: [#2](https://github.com/jahnavi-s-it/Museum-of-Dead-Tech/issues/2)
- PR: [#6](https://github.com/jahnavi-s-it/Museum-of-Dead-Tech/pull/6)
- Branch: `feat/modal-keyboard-navigation` → `main`
- Root cause: the exhibit detail `<dialog>` only responded to clicks; there was no keyboard handler for cycling exhibits.
- Fix: track the current exhibit index on the modal, handle ArrowLeft/ArrowRight only while the modal is open, ignore events from form fields, wrap at both ends, and prevent default scrolling. Added a dependency-free fake-DOM test.
- Checks: `node --check script.js`; fake-DOM test 13/13 passed.

### esploro-group/carveout #137 — validate `--sign-out` inputs
- Issue: [#135](https://github.com/esploro-group/carveout/issues/135)
- PR: [#137](https://github.com/esploro-group/carveout/pull/137)
- Branch: `fix/sign-out-validation` → `main`
- Root cause: `--sign-out` could be passed without `--sign`, or resolve to the same file as `--sign`/facts, causing unclear behavior or overwriting inputs.
- Fix: make `--sign-out` without `--sign` a usage error (exit 2), and refuse when `--sign-out` resolves to the signing key or facts file; add tests and changelog entry.
- Checks: `pytest tests/test_sign.py -q` 42 passed; ruff check/format clean.
- Status: **Merged** by maintainer 2026-12-31.

### aryankahar31/runx #109 — document cache path JSON
- Issue: [#100](https://github.com/aryankahar31/runx/issues/100)
- PR: [#109](https://github.com/aryankahar31/runx/pull/109)
- Branch: `docs/cache-dir-json` → `main`
- Change: document the exact `runx --json cache dir` contract (`{"path": ".../runtimes"}`), clarify it is the cache directory rather than `RUNX_HOME`, and add `jq`/`sed` parsing examples plus how to recover `RUNX_HOME`.
- Checks: contract verified from `src/cli_cache.rs` and existing integration test; `cargo fmt --check` passes. `cargo build/test` not run because crates.io was unreachable and locked crates were missing.

### Raven-Scout/Scout #1302 — refuse empty KB search pattern
- Issue: [#1294](https://github.com/Raven-Scout/Scout/issues/1294)
- PR: [#1302](https://github.com/Raven-Scout/Scout/pull/1302)
- Branch: `fix/kb-search-empty-pattern` → `main`
- Root cause: an empty string is a valid regex matching every line, so `scoutctl kb search ""` walked the vault and printed unrelated output instead of rejecting the pattern.
- Fix: `cmd_search` raises `UsageError("the pattern is empty")` (exit 2) for an empty/whitespace-only pattern; add unit tests and changelog fragment.
- Checks: `py_compile` passed for the changed files; pytest/ruff not run because the engine venv dependencies could not be installed (network blocked).

### Tejo0507/anyface #389 — keep a leading line break in web output
- Issue: [#345](https://github.com/Tejo0507/anyface/issues/345)
- PR: [#389](https://github.com/Tejo0507/anyface/pull/389)
- Branch: `fix/leading-newline-web` → `main`
- Root cause: browsers drop a single newline immediately after `<pre>`/`<textarea>` start tags, so results beginning with `\n` lost their first line break in rendering and the Copy button.
- Fix: add one newline after the start tag only when the text already starts with a newline, covering visible result blocks, hidden copy blocks, and textarea outputs.
- Checks: pytest 317 passed / 140 skipped (optional extras unavailable); interface/web/more_types 153 passed; ruff check/format clean; mypy changed files clean.

### puneet-chandna/Lattora #73 — record DISK_LOW when final status cannot be saved
- Issue: [#72](https://github.com/puneet-chandna/Lattora/issues/72)
- PR: [#73](https://github.com/puneet-chandna/Lattora/pull/73)
- Branch: `fix/disk-full-status` → `main`
- Root cause: a full disk at the end of a run could leave `runner.json` stale and `runner.json.tmp` behind, making the run look lost and the explanation guess "killed, or disk full".
- Fix: reserve a 64 KiB `runner.reserve` file at start, release it immediately before the final save, retry the small final record as `failed` + `DISK_LOW` if needed, clean up the temp file on save failure, and map engine-noticed full-disk errors to `DISK_LOW` in `lattora explain`.
- Checks: Windows logic harness `check-fix.py` 17 checks passed; POSIX unittest suite requires Linux/macOS and was not run on this Windows workstation.

### wuisabel-gif/MemWhale #1040 — report size limit instead of invalid UTF-8
- Issue: [#1039](https://github.com/wuisabel-gif/MemWhale/issues/1039)
- PR: [#1040](https://github.com/wuisabel-gif/MemWhale/pull/1040)
- Branch: `fix/prompt-size-limit` → `main`
- Root cause: `read_stdin` read one extra byte to detect overflow, which could be the first byte of a multi-byte UTF-8 character; decoding then reported "invalid UTF-8" instead of the size limit.
- Fix: read raw bytes up to 64 KiB + 1, check `len > 64 KiB` before decoding, and only then call `String::from_utf8`; malformed UTF-8 within the limit still gets the UTF-8 error.
- Checks: isolated prompt tests 9 passed; `cargo test -p memorywhale-cli` 653 passed; `cargo fmt`/`clippy` clean; manual binary checks passed.

### cmccomb/rust-automl #105 — preserve preprocessor state on failed refit
- Issue: [#98](https://github.com/cmccomb/rust-automl/issues/98)
- PR: [#105](https://github.com/cmccomb/rust-automl/pull/105)
- Branch: `fix/preprocessor-refit-atomic` → `main`
- Root cause: `Preprocessor::fit_transform` cleared the previous fitted steps before fitting, so a mid-pipeline failure left partial state that `preprocess` silently used.
- Fix: fit into a fresh prospective `Preprocessor` and install the fitted steps only after all steps succeed; on error the previous state stays intact.
- Checks: `cargo test --test preprocessing` 9 passed; full `cargo test` passes; `cargo fmt`/`cargo doc` clean; clippy `-D warnings` fails only on a pre-existing `unused_mut` outside this diff.

### cmccomb/rust-automl #106 — classification example that reloads probabilities
- Issue: [#99](https://github.com/cmccomb/rust-automl/issues/99)
- PR: [#106](https://github.com/cmccomb/rust-automl/pull/106)
- Branch: `docs/classification-example` → `main`
- Change: new `examples/classification_persistence.rs` fits a decision tree on labels 2 and 7, saves it to a temp path, reloads it, and asserts raw-feature predictions, class labels, and the probability matrix match; `src/cookbook.rs` embeds the example and `docs/persistence.md` links it.
- Checks: `cargo run --example classification_persistence` exit 0; `cargo test` 11 unit + 120 integration + 36 doctests pass; `cargo fmt --check` clean; clippy fails only on a pre-existing lint outside the diff.

### seanpurvisai/demarly #95 — deliver replies to the intended open handoff
- Issue: [#60](https://github.com/seanpurvisai/demarly/issues/60)
- PR: [#95](https://github.com/seanpurvisai/demarly/pull/95)
- Branch: `fix/directed-handoff-reply` → `main`
- Root cause: a directed reply to a named agent could create a new handoff behind its unanswered question, and an unaddressed reply could be assigned to the wrong worker when several agents were waiting.
- Fix: route a single `@agent` mention to that agent's open handoff (answering a `needs_input` question or adding a follow-up), ask for a reply choice when several agents/handoffs are waiting, and update the desk composer/docs to match.
- Checks: `py_compile` passed; pytest rules tests 31 passed; vitest messages tests 18 passed; full Postgres/web typecheck suite not run on this offline host.

### Tejo0507/anyface #432 — show subcommand usage after unknown option
- Issue: [#153](https://github.com/Tejo0507/anyface/issues/153)
- PR: [#432](https://github.com/Tejo0507/anyface/pull/432)
- Branch: `fix/cli-subcommand-usage` → `main`
- Root cause: an unknown option after a subcommand was reported by the top-level parser, printing the whole program's usage instead of the subcommand's.
- Fix: record subcommand parsers and use `parse_known_args` so the error names the command and shows its own usage.
- Checks: pytest 336 passed / 140 skipped; ruff clean; mypy no errors in the changed file; rebased after upstream #425 landed.

### Tejo0507/anyface #433 — keep empty list items in the web form
- Issue: [#346](https://github.com/Tejo0507/anyface/issues/346)
- PR: [#433](https://github.com/Tejo0507/anyface/pull/433)
- Branch: `fix/web-list-empty-default` → `main`
- Root cause: the web form wrote list values one item per line and read them back with `splitlines()`, dropping empty lines.
- Fix: render/parse list defaults with empty items or embedded line breaks as JSON so the default round-trips unchanged; normal lists stay unchanged.
- Checks: pytest 337 passed / 140 skipped; ruff clean; mypy no errors in the changed file.

### kimgranlund/stemma #1363 — report overlapsLeft only for real overlaps
- Issue: [#1361](https://github.com/kimgranlund/stemma/issues/1361)
- PR: [#1363](https://github.com/kimgranlund/stemma/pull/1363)
- Branch: `fix/overlaps-left-real` → `main`
- Root cause: `unionPreview` derived `overlapsLeft` from `pathOps.union(closed).changed`, which is true for clockwise outer paths even when nothing overlaps.
- Fix: compare shapes via `pathsOverlap(closed)` after flattening/keying paths, so direction/start point/curve representation no longer causes false positives.
- Checks: drawing 38/38, pathops 12/12, session 62/62, ops/script 74/74, quadratic/plan 115/115, drawing-union eval 2/2, lint selftest passed.

### olo-labs/olo #895 — document Python and JSON project detection
- Issue: [#887](https://github.com/olo-labs/olo/issues/887)
- PR: [#895](https://github.com/olo-labs/olo/pull/895)
- Branch: `docs/cli-python-json-detection` → `main`
- Change: document `pyproject.toml` and `toolgate.json` detectors in the CLI README, matching `tool-sdk/cli/src/project.rs`.
- Checks: docs-only; markers verified against source.

### cmccomb/human_regex #27 — handle empty alternatives in `logical::or`
- Issue: [#26](https://github.com/cmccomb/human_regex/issues/26)
- PR: [#27](https://github.com/cmccomb/human_regex/pull/27)
- Branch: `fix/empty-alternation` → `main`
- Root cause: `logical::or` read `options[0]` directly and panicked on an empty alternatives slice.
- Fix: empty `or` now returns `(?:[^\s\S])`, a non-capturing class that never matches; doc comment/doctest added.
- Checks: `cargo test --test patch_regressions` 11 passed; full `cargo test` including 3 examples and 66 doctests passed; `cargo fmt --check` clean.

### magoon-labs/gamelord #673 — keep Library buttons visible with long paths
- Issue: [#668](https://github.com/magoon-labs/gamelord/issues/668)
- PR: [#673](https://github.com/magoon-labs/gamelord/pull/673)
- Branch: `fix/library-path-overflow` → `main`
- Root cause: the Settings layout row was a grid item with default `min-width: auto`, so a long ROM path expanded the grid column beyond the dialog and `overflow-hidden` clipped the buttons.
- Fix: add `min-w-0` to the layout row so the existing `truncate` on the path takes effect and the action buttons stay visible.
- Checks: renderer vitest 219 passed; desktop typecheck/lint/format clean; headless Chromium layout check with a 193-char path confirmed buttons visible and path truncated.

### olo-labs/olo #896 — correct starter-template license docs
- Issue: [#888](https://github.com/olo-labs/olo/issues/888)
- PR: [#896](https://github.com/olo-labs/olo/pull/896)
- Branch: `docs/starter-license-headers` → `main`
- Change: correct the starter README claim that templates carry no license header; document that Python templates and Gradle bootstrap scripts retain the OLO Labs copyright/Apache-2.0 SPDX notice.
- Checks: docs-only; verified against the checked-in starter files.

### Tejo0507/anyface #442 — suggest closest name after CLI typo
- Issue: [#152](https://github.com/Tejo0507/anyface/issues/152)
- PR: [#442](https://github.com/Tejo0507/anyface/pull/442)
- Branch: `feat/cli-typo-suggestions` → `main`
- Change: use `difflib.get_close_matches` to append "Did you mean ...?" for mistyped commands, options (including `--opt=value` and server flags), and choices; unrelated typos get no hint and exit code stays 2.
- Checks: full pytest 524 passed / 32 skipped; ruff and mypy checks per agent.

### Tejo0507/anyface #451 — suggest closest function name in launcher
- Issue: [#332](https://github.com/Tejo0507/anyface/issues/332)
- PR: [#451](https://github.com/Tejo0507/anyface/pull/451)
- Branch: `feat/launcher-function-suggestion` → `main`
- Change: `anyface tools.py:reszie` now lists available public functions and appends `Did you mean 'resize'?` using the shared `closest_name()` helper; far-off names get no suggestion; list is capped at 10 with `and N more`.
- Checks: test_launcher 14 passed; full pytest 528 passed / 32 skipped; ruff check/format clean; mypy clean.

### olo-labs/olo #897 — qualify premium-model troubleshooting advice
- Issue: [#890](https://github.com/olo-labs/olo/issues/890)
- PR: [#897](https://github.com/olo-labs/olo/pull/897)
- Branch: `docs/troubleshooting-premium-model` → `main`
- Change: correct the troubleshooting row to say premium is inactive only in local-first configurations that leave it unattached; active three-tier configurations such as `portable-summary` include the premium OpenRouter deployment, with a link to the model guide.
- Checks: docs link checker 11 tests passed; check_links 481 files passed; quality.py passed; git diff --check clean.

### cmccomb/mocktave #21 — robust dense matrix parsing
- Issue: [#19](https://github.com/cmccomb/mocktave/issues/19)
- PR: [#21](https://github.com/cmccomb/mocktave/pull/21)
- Branch: `fix/dense-matrix-tokenization` → `main`
- Root cause: dense matrix data removed only the first space and split on single spaces, so repeated whitespace produced empty tokens that became `NaN` and shifted entries; too few tokens panicked.
- Fix: tokenize with `split_whitespace()` and fill declared `rows x columns` by position, ignoring extras and leaving missing cells at `0.0`.
- Checks: `cargo test --lib --tests` 10 unit + 2 integration passed; `cargo fmt --check` clean; doctests requiring Docker fail pre-existing.

### Tejo0507/anyface #459 — exit quietly with 130 on Ctrl+C
- Issue: [#443](https://github.com/Tejo0507/anyface/issues/443)
- PR: [#459](https://github.com/Tejo0507/anyface/pull/459)
- Branch: `fix/cli-ctrl-c-exit` → `main`
- Change: catch `KeyboardInterrupt` in `run_cli()` and exit 130 without a traceback for sync, async, and streaming paths; cancel/drain tasks only when not already done.
- Checks: targeted/full pytest and mypy per PR; manual smoke confirmed exit 130 for sync/async/generator.

### olo-labs/olo #898 — explain Git-hook prerequisites before first commit
- Issue: [#891](https://github.com/olo-labs/olo/issues/891)
- PR: [#898](https://github.com/olo-labs/olo/pull/898)
- Branch: `docs/git-hook-prerequisites` → `main`
- Change: scope the "no Docker needed" advice to fresh clones and explain that existing checkouts with `npm ci`-installed hooks need Docker/browser tooling before the first docs commit, linking to the foundation guide.
- Checks: docs link checker 11 tests passed; check_links 481 files passed; quality.py passed; git diff --check clean.

### Ibrahem-al/loadcap #269 — use the Maven wrapper in VS Code extension
- Issue: [#263](https://github.com/Ibrahem-al/loadcap/issues/263)
- PR: [#269](https://github.com/Ibrahem-al/loadcap/pull/269)
- Branch: `fix/vscode-maven-wrapper` → `main`
- Change: make the VS Code extension invoke `./mvnw` instead of a bare `mvn` build; add a regression test.
- Checks: `node --test test.js` 8 pass; reverting the fix makes the new test fail.

### Tejo0507/anyface #475 — give tools a `--version` option
- Issue: [#154](https://github.com/Tejo0507/anyface/issues/154)
- PR: [#475](https://github.com/Tejo0507/anyface/pull/475)
- Branch: `feat/tool-version-option` → `main`
- Change: `App(title=..., version=...)` adds a tool-level `--version` that prints `<prog> <version>` and exits 0; the version also reaches the REST/OpenAPI `info.version`; without a version, behavior is unchanged.
- Checks: full pytest 559 passed / 32 skipped (baseline 540 passed); ruff check/format clean; mypy clean (33 files).

### 25mohit/tv-info #31 — tie People filter preview to latest typed name
- Issue: [#29](https://github.com/25mohit/tv-info/issues/29)
- PR: [#31](https://github.com/25mohit/tv-info/pull/31)
- Branch: `fix/people-filter-preview-lifecycle` → `main`
- Root cause: the inline name-search preview had its own request lifecycle, so a failed lookup left stale people selectable and a late response could replace a newer result.
- Fix: reuse the repository's shared `SearchLifecycle`, which already keeps UI state tied to the most recent query; clear stale matches immediately and ignore cancelled/superseded responses.
- Checks: 12 regression tests passed (stale clearing, abort handling, out-of-order responses, error vs empty, pending-query filtering).

### ostrojs/http #50 — unit tests for Request input and Response helpers
- Issue: [#45](https://github.com/ostrojs/http/issues/45)
- PR: [#50](https://github.com/ostrojs/http/pull/50)
- Branch: `test/http-helper-unit-tests` → `master`
- Change: test-only additions covering `Request.only()`/`except()`/`boolean()`/`input()` edge cases (missing keys, nested objects, boolean string parsing, falsy defaults) and `Response` `json()`/`download()`/`attachment()`/`status()`/`header()`/`type()`/`removeHeader()`/`append()`/`vary()` helpers.
- Checks: `npm test` 7 suites / 105 tests passed, 0 failed; `npm run build` passed (lint:check + ostro-build).

## Landed / Merged
- [decimal-labs/agentversion #8](https://github.com/decimal-labs/agentversion/pull/8) — landed on main by the maintainer 2026-12-31; credited as co-author.
- [decimal-labs/skillevaluation #8](https://github.com/decimal-labs/skillevaluation/pull/8) — landed on main by the maintainer 2026-12-31; credited as co-author.
- [stackshy/cloudemu #2375](https://github.com/stackshy/cloudemu/pull/2375) — merged 2026-12-31.
- [esploro-group/carveout #137](https://github.com/esploro-group/carveout/pull/137) — merged 2026-12-31.
- [Tejo0507/anyface #389](https://github.com/Tejo0507/anyface/pull/389) — merged 2026-12-31.
- [wuisabel-gif/MemWhale #1040](https://github.com/wuisabel-gif/MemWhale/pull/1040) — merged 2026-12-31.
- [Tejo0507/anyface #432](https://github.com/Tejo0507/anyface/pull/432) — merged 2027-01-01.
- [Tejo0507/anyface #433](https://github.com/Tejo0507/anyface/pull/433) — merged 2027-01-01.
- [Tejo0507/anyface #442](https://github.com/Tejo0507/anyface/pull/442) — merged 2027-01-01.
- [Tejo0507/anyface #451](https://github.com/Tejo0507/anyface/pull/451) — merged 2027-01-01.
- [Tejo0507/anyface #459](https://github.com/Tejo0507/anyface/pull/459) — merged 2027-01-01.

## Notes
- All PRs above are open at the time of writing unless listed under Merged; this log is updated as they are reviewed or merged.
