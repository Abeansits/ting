# Changelog

All notable changes to Ting will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Graceful Ctrl-C/SIGTERM/SIGHUP cancellation with command-group cleanup,
  interrupted status/events, and checkpoint recovery.
- A distinct `stalled` stop reason when consecutive revision rounds repeat all
  participant answers without convergence; unresolved dissent remains in output.

- `ting resume` with durable operation checkpoints, recorded execution options,
  input/output fingerprints, and a single-runner lock. Completed calls are reused;
  missing outputs are restored and changed evidence invalidates dependent work.
- Resumed-attempt event replay and archival of obsolete rounds/reports. Legacy
  sessions without execution records remain readable but cannot be safely resumed.

### Fixed

- `ting list` and `ting preset list` now pad names and IDs by terminal width
  and shorten topics and commands without splitting accented characters or emoji.

## [0.5.0-rc.2] - 2026-09-19

Follow-up preview containing export metadata escaping. Full live-model regression
remains pending.

### Fixed

- Escape model metadata and evaluation score cells in HTML exports, matching the
  treatment of other untrusted report text.

## [0.5.0-rc.1] - 2026-09-19

Release candidate for the reliability and public-welcome milestones. Unit,
cross-platform, packaging, and browser smoke checks have passed; a full live-model
regression remains pending. Treat this as an early preview.

### Added

- MIT license and matching package metadata, with upstream report-library notices retained.
- `ting doctor` checks live-run prerequisites without executing presets or
  contacting providers, with optional participant checks and JSON output.
- Execution/privacy/cost documentation and scoped contributor starter issues.
- `ting demo`: an embedded, hand-written two-round sample with disagreement,
  revision, metrics, and final dissent. No model CLIs or API keys are needed.
  Use `--no-serve` to create the sample without starting the dashboard.
- Contributor guide, bug/feature and PR templates, and support/security guidance.
- Formatting and Clippy checks, a tested Rust 1.88 minimum, and Linux/macOS CI
  coverage for Rust and the Go TUI. Stacked PRs now receive CI too.

### Fixed

- Retire unused quorum, late-response, and prior-context controls from generated
  metadata. Unsupported custom policy values now fail before execution, while
  historical sessions remain readable. Validate timeouts without integer overflow.
- Make `--max-rounds` a hard ceiling, including low-agreement discussions. Final
  metadata records whether the forum converged or exhausted its round budget.
- Export forum and evaluation reports with embedded renderer/sanitizer assets and
  upstream notices. No CDN is required. Reports block automatic network resources
  and omit images/media from model Markdown. Correct the report's repository link.
- Truncate topic and preset-command list cells at Unicode character boundaries,
  preventing panics on emoji and non-Latin text.
- Reject duplicate participant names before a run starts, including evaluation
  callers. Response-write failures abort instead of reporting a response that
  was never saved.
- Persist run outcomes separately from final artifacts. Failed finalization no
  longer appears complete; `status`, `list`, and `result` use the outcome record.
  The browser and TUI handle failure events, and the browser recognizes a dead
  runner as interrupted when served again. Legacy completion requires all four
  final artifacts rather than only a synthesis file.
- Reject missing, duplicate, malformed, non-finite, and out-of-range convergence
  and alignment scores instead of substituting 5. Judgment calls retry once;
  exhausted convergence evaluation aborts with an explicit error, while optional
  alignment scoring warns and remains unavailable.
- Emit forum-start, round-start, and participant-response dashboard events from
  real runs, including human responses. Browser replay ignores already-applied
  sequence numbers, preventing duplicate convergence history after reconnects.
- Give each participant an explicit forum identity, including aliases using the
  same model. Save personalized inputs under `round-N/prompts/<name>.md` and
  point human participants to their own prompt so cross-exam assignments are
  unambiguous.
- Enforce the configured Fire Keeper deadline for default Claude calls as well
  as custom commands. Both use the same process runner, which terminates the
  process group on timeout and reaps the child before returning. Zero-duration
  timeouts can no longer race with publication of the child PID.
- Preserve judge-identified disagreements after convergence and always examine
  final participant positions when generating dissent. Reaching the stopping
  threshold no longer implies unanimity. Hollow-consensus warnings also appear
  in the dissent document, and terminal/HTML results no longer hide dissent based
  on a matching sentence. Converged forums now make one additional synthesis
  model call for the final dissent pass.

## [0.4.1] - 2026-04-23

### Fixed

- **Silent participant drop when codex fails the trust check.** Running
  `ting new --participant codex ...` from a directory codex didn't trust
  (e.g. `/tmp`) used to print one buried `✗ codex failed: Not inside a
  trusted directory ...` line and silently proceed with the survivors. The
  synthesis was generated as if every requested participant had spoken,
  misleading the user about whose voice was in the room.

  Two changes close the hole:

  - **Built-in `codex` preset now passes `--skip-git-repo-check`**, codex's
    own escape hatch for programmatic invocation. The trust check is a UI
    affordance for interactive `codex` use; for ting's case (the user
    explicitly opted in via `--participant codex`, ting feeds the prompt
    and consumes stdout) it's not load-bearing. The flag eliminates the
    failure entirely. Custom commands (`--participant codex:command:...`)
    and user presets in `~/.ting/config.toml` are unaffected — they keep
    whatever the user wrote.

  - **Command-participant failures now abort the round.** Previously, if
    any command participant errored mid-round, ting printed a single
    warning and continued with the survivors, making a synthesis built on
    partial data indistinguishable from one built on complete data. As of
    v0.4.1, any failed command participant aborts the forum with a message
    naming the failed participants and their errors. Defense in depth for
    any future startup failure (custom codex command without the skip flag,
    transient API failure, auth expiry, rate limit, etc.). Manual
    participant timeouts continue to honor `late_policy`.

## [0.4.0] - 2026-04-21

First release of the live dashboard stack: an append-only JSONL event log
emitted by the Fire Keeper, an axum-backed HTML dashboard, and a standalone
Go TUI — all reading the same on-disk contract so a forum's state can be
replayed or observed without coupling the renderer to the orchestrator.

### Added

- **Dashboard event contract** (#1) — append-only `dashboard-events.jsonl` per
  forum with a versioned envelope (`version`, `seq`, `forum_id`, `timestamp`,
  `type`, `payload`). Monotonic `seq` is the authoritative ordering key;
  `timestamp` is informational. Writes are `O_APPEND` + `\n`-terminated
  + `sync_data()`, atomic per-line under `PIPE_BUF`. The v0.4 runtime
  emits five event types: `classifier_metrics`, `metric_scores`,
  `synthesis`, `convergence`, `forum_complete`. The contract also
  reserves five more for a future phase — `forum_started`, `round_started`,
  `participant_response`, `claims`, `alignment` — with schemas and
  reader guards in place today. A `dashboard-state.json` snapshot
  format (temp + rename + directory fsync) is defined and fully
  exercised by tests; `run_forum` does not yet write one in production,
  so clients currently seed from the SSE `init` frame. JSON Schema
  (Draft 2020-12) for both the envelope and the snapshot lives under
  `schemas/`, alongside `CONTRACT.md` covering reader/writer guarantees,
  versioning, and cross-language notes.

- **Pre-round Fire Keeper classifier** (#2) — before round 1, when
  `--dashboard` is on, the Fire Keeper generates 5–10 question-specific
  metrics plus a mandatory `dissent_axis`, writes `round-0/metrics.json`,
  and emits a `classifier_metrics` event. Resume re-validates the on-disk
  file and backfills a missing event if a prior run crashed between the
  write and the log append. `--no-classifier` opts out.

- **Per-round metric scoring** (#3) — after each round's responses land, the
  Fire Keeper scores every classifier metric in a single batched pass,
  writes `round-N/metric-scores.json`, and emits a `metric_scores` event.
  Resume semantics mirror the classifier (file re-validated; event
  backfilled if missing). Scoring failures are warn-and-continue so a
  classifier hiccup cannot abort the forum. `--no-metric-scoring` opts out.

- **Dashboard HTTP server** (#4, #5, #6) — `axum` 0.8 router bound to
  loopback only, default port `3420`:
  - `GET /` serves the dashboard HTML shell.
  - `GET /api/state` returns the compacted snapshot when
    `dashboard-state.json` exists on disk (404 otherwise).
  - `GET /api/events` is an SSE stream: `event: init` (snapshot) →
    `event: update` (full log replay) → live events deduped by `seq` →
    `event: ping` every 15s → clean close on `forum_complete`.
  - Tailer uses `notify` + cursor-based incremental reads, buffers
    partial trailing lines, recovers from truncation, and catches up on
    events written before the watcher armed.
  - HTML/CSS/JS live under `src/static/` and are `include_str!`-ed.
    Metric bars, convergence SVG gauge, and status pills animate in pure
    CSS. The Dissent Axis is always pinned to the top of the metrics
    panel. Static routes set `X-Content-Type-Options: nosniff`.

- **`ting new --dashboard`** (#7) — co-schedules the HTTP server alongside
  the forum on a `spawn_blocking` task, with structured-concurrency
  shutdown (forum-error-wins reconcile). New flags: `--port <N>`,
  `--no-open`. When stderr is a TTY the dashboard URL auto-opens in the
  browser; the child process is reaped in a detached thread so it never
  becomes a zombie.

- **`ting serve <forum-id>`** (#7) — serves the dashboard against an
  existing forum directory without running a new round. Detects completed
  vs in-progress. Graceful Ctrl+C with a 5s force-exit fallback so a
  long-lived SSE client cannot hang the process. Same `--port` and
  `--no-open` flags.

- **Go TUI** (#8, #9) — a standalone terminal client under `tui/`, built
  on Bubble Tea + Lip Gloss + fsnotify. Reads `dashboard-state.json` for
  the initial frame, tails `dashboard-events.jsonl` for live updates; no
  HTTP coupling to the Rust binary. Renders a header with status +
  elapsed + seq, topic and participant chips, a rounds table with a
  progress bar, per-axis metric bars with round-indexed sparklines (the
  Dissent Axis always in reverse-video), a convergence panel with chained
  history, and a focusable synthesis list. Keys: `q`/Ctrl-C/Esc quit,
  `r` reload, `?` help, `↑`/`↓` or `j`/`k` focus rounds, `1`–`9` jump,
  `0` clear.

- **CI** (#8) — new `Go TUI` GitHub Actions workflow running `gofmt`,
  `go vet`, `go build ./...`, and `go test -race -count=1`, guarding
  the new module from day one.

### Changed

- **`ting new` CLI** (#2, #3, #7) — new flags: `--dashboard`,
  `--no-classifier`, `--no-metric-scoring`, `--port <N>`, `--no-open`.
  Without `--dashboard`, behavior is bit-for-bit identical to v0.3: no
  new disk side effects, no event log, no classifier call.
- **Startup banner** — now reports `v0.4.0` (driven by
  `CARGO_PKG_VERSION`).

### Fixed

- **Dashboard lifecycle events** (#10) — `run_forum` now emits the
  `synthesis`, `convergence`, and `forum_complete` events that Phase 2C
  built widgets for but no earlier phase wired. Without this, the
  dashboard's Latest Synthesis and Convergence gauge rendered empty on a
  live run. Emission is gated on a new `RunOptions::emit_events` flag
  tracking `--dashboard` (independent of `--no-classifier`). Additional
  fixes folded in: non-finite judge scores are filtered in
  `parse_judge_response` (serde_json panics on NaN/inf), and the
  `ForumCompletePayload.rounds_used` schema constraint was relaxed to
  `minimum: 0` so zero-round degenerate runs still close the stream
  cleanly.

## [0.3.0] - 2026-03-29

Initial public release.
