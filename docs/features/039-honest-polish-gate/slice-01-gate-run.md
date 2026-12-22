# Slice 01 — factory docs gate --run

**Source**: [`prd.md`](prd.md) → §3 FR-1. **Depends on**: — (independent: touches only `src/docs/gate.rs`, `src/cli/docs.rs`, `src/metrics.rs` and their tests; no other slice writes them)
**Created**: 2026-12-22

**Progress**: Built `factory docs gate --run` (`src/cli/docs.rs`, `src/docs/gate.rs`: shared `commands` helper for print and run paths, `memcap::shell_command` in repo root with inherited stdio, first non-zero exit / `128 + signal`, `--run` clash checks and stderr `"no gate declared"`, numeric positional hint) and `is_gate_run` in `src/metrics.rs`, with tests in `tests/docs_lifecycle.rs` and `src/metrics.rs`. Per `BLOCK-1` resolution, updated `tests/harness/mod.rs` so `find_in_path` skips enclosing worker shims and `build_env` mirrors host `PATH` directories without provider CLIs (`Provider::ALL`).
- Deliberate-red checks (hand-stubbed, then restored green):
  - `metrics::tests::docs_gate_run_classifies_as_run_gate_and_records_a_worker_row`: failed `left: Run, right: RunGate` at `src/metrics.rs:672` with `is_gate_run` stubbed off.
  - `gate_run_executes_gate_and_returns_its_status`: failed `left: 0, right: 3` at `tests/docs_lifecycle.rs:289` with `exec_commands` return stubbed to `Ok(0)`.
  - `gate_run_full_stops_at_first_red_and_runs_final_on_green`: failed `left: 0, right: 4` at `tests/docs_lifecycle.rs:319` with `exec_commands` return stubbed to `Ok(0)`.
  - `gate_run_rejects_clashing_flags_and_missing_gate`: failed `left: 0, right: 2` on `["gate", "--run", "--inner"]` at `tests/docs_lifecycle.rs:347` with `--run && --inner` guard stubbed off.
  - `gate_run_numeric_positional_hints_no_feature_number`: failed at `tests/docs_lifecycle.rs:374` (missing `"takes no feature number"`) with the digit check stubbed off.
- Inner loop: 3 runs, 2 red, 10 min — caught host `/usr/bin/codex` and enclosing worker `git` shim leaking into fixture `PATH` (`tests/preflight.rs:696`, `tests/worker.rs:340,490`, resolved per `BLOCK-1`); final run green (`cargo fmt`, `cargo clippy --all-targets -- -D warnings`, all unit & integration tests pass, 183s).
- Deliberate deviations: minimal `tests/harness/mod.rs` PATH isolation fix included in slice 01 per `BLOCK-1` resolution.
- Checkpoint 1 evidence (FR-1): `cp-1/FR-1/gate-transcript.txt`

**Slice**: `factory docs gate --run` executes the gate (`--run --full`: `gate`, then `final`) and exits with the command's status, while every printing form stays byte-for-byte as it is. A numeric positional gets a "takes no feature number" hint. The stream classifier counts `factory docs gate … --run` as a gate run. The skill text that tells polish to use it is slice 04.

## Current code / environment

- **Every printing path returns `Ok(0)`**: `src/docs/gate.rs:561-578`. `--full` with a `final` prints `compose_full(declared, final)` (`:561-575`), else prints `declared` (`:576-578`). The `!` detail line goes to stderr. Nothing executes.
- **Exit 1 only when nothing is declared**: `:528-559` (`no gate declared` path returns `i32::from(none)`); `--inner` with no inner and no gate returns 1 silently (`:521`).
- **Stray positional**: `:499-503` — `Some(other) => Err("unknown gate argument …; usage: …")`. That error exits 2 through the CLI (`tests/docs_lifecycle.rs:161-164` asserts exit 2 for a usage error).
- **Flag plumbing**: `Flags { inner, final_gate, full, candidates }` (`src/docs/gate.rs:435-441`); clap's `Gate { args, inner, final_gate, full, candidates }` (`src/cli/docs.rs:82-92`), handed to `gate::run` at `src/cli/docs.rs:~327-336`.
- **The shell the checkpoint uses**: `memcap::shell_command` (`src/memcap.rs:197-226`) builds `sh -c <cmd>`, wrapped in `systemd-run` only with a cap. `--run` uses plain `sh -c` (no cap, PRD FR-1), run in the repo root, stdio inherited so output streams.
- **`compose_full`** (`src/docs/gate.rs:682-700`) refuses a multi-line `gate` or an unquoted `#` comment. `--run --full` must not go through the composed string; it runs `gate`, and only on exit 0 runs `final`, as two `sh -c` calls. One helper returns the command list both the print and the run paths read, so they cannot drift (PRD FR-1 accepted cost).
- **Classifier**: `metrics::bash_kind` (`src/metrics.rs:109-127`) returns `RunGate` only when the collapsed command contains the gate or inner string. `factory docs gate --run` contains neither. `record_exit` turns each `RunGate` call into a `gates` row, `source = "worker"`, `kind = "slice"` (`src/metrics.rs:557-578`). Existing classifier tests: `bash_kinds_follow_the_first_command_after_cd_and_env` (`src/metrics.rs:622`).
- **Not handled: `--run --inner`** — PRD §10, cut 2026-12-22. `--run` with `--inner` is a usage error. Do not add it.
- **Not handled: a separate recording path for `--run`** — PRD §10. The classifier row is the record. Do not add a `gates` insert to the CLI.
- **Existing print tests stay unchanged**: `tests/docs_lifecycle.rs:153-280` (`factory_docs_gate_full_prints_final_and_a_blank_final_is_invalid` and neighbours) use `fx.docs_output(&["gate", …])`. Fixture gate is `./gate.sh` (`tests/fixture/gate.sh`), green unless `scenario/gate` says `red`.

## Tasks

### 1. `--run` executes and exits with the status — high — blocked by: —
**Source**: §3 FR-1: "`factory docs gate --run` runs `gate`. `--run --full` runs `gate`, then `final` when it is declared … It streams output and exits with the command's status. `--full` stops at the first red, so a red `gate` never runs `final`."

`src/cli/docs.rs`: add `#[arg(long)] run: bool` to `Gate`, pass it in `Flags`. `src/docs/gate.rs`: add `run: bool` to `Flags`. In `run()`: `--run` with `set`, `--inner` or `--candidates` → `Error::Msg` usage error naming the clash. No gate declared → "no gate declared" on stderr, `Ok(1)`. Otherwise print the `!` unverified/missing detail to stderr as today, then run each command of the list (`[gate]`, or `[gate, final]` under `--full` with a `final` declared) via `sh -c` in `root`, inheriting stdio; return the first non-zero code, else 0. A child killed by a signal returns `128 + signal`. Factor the command list into one function that the print path also uses.

**Acceptance:** new tests in `tests/docs_lifecycle.rs`, `gate_run_*` names: with `gate = "exit 3"` `--run` exits 3; with `gate = "true"` exits 0; with `gate = "true"` and `final = "exit 4"` `--run --full` exits 4; with `gate = "exit 2"` and `final = "touch ran-final"` `--run --full` exits 2 and `ran-final` does not exist; `--run --inner` and `--run --candidates` exit 2; no gate declared → exit 1 with "no gate declared" on stderr. Every existing `tests/docs_lifecycle.rs` gate print assertion passes unchanged.

### 2. Numeric positional hint — medium — blocked by: —
**Source**: §3 FR-1: "A numeric positional (`factory docs gate 039`) → the usage error gains '`factory docs gate` takes no feature number'."

`src/docs/gate.rs:499-503`: when `other` parses as digits only, append "`factory docs gate` takes no feature number" to the message.

**Acceptance:** `factory docs gate 039` exits non-zero and its stderr contains "takes no feature number"; `factory docs gate bogus` does not contain it.

### 3. Classify `--run` as a gate run — high — blocked by: —
**Source**: §3 FR-1: "`bash_kind` classifies a `factory docs gate … --run` command as `Kind::RunGate`."

`src/metrics.rs:109-127`: before the substring check, return `Kind::RunGate` when the command's words include `factory` (any path, via `shell::program`), then `docs`, `gate`, and a `--run` flag. Keep the early `ctx_kind` / grep / sed / cat returns first.

**Acceptance:** unit test beside `bash_kinds_follow_the_first_command_after_cd_and_env`: `factory docs gate --run --full`, `cd /r && ~/.cargo/bin/factory docs gate --run` → `RunGate`; `factory docs gate --full` (print only) → `Run`; `cat factory docs gate --run` stays `BashCat`.

### 4. Verify — medium — blocked by: 1, 2, 3
`cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test -q` _(the inner loop; the full gate runs at this slice's checkpoint)_

**Acceptance:** inner loop green, one commit.

### 5. Prove — at the checkpoint — blocked by: 4
§8 QA plan row **FR-1**: run `cargo test --test docs_lifecycle gate_run`, the transcript showing `--run` exits with the gate's status, `--full` stops at the first red, the numeric positional names the mistake, and the bare print is unchanged.

**Acceptance:** after the checkpoint, the FR-1 row has its transcript in this slice's Progress.

**Code-review fixes (2026-12-22).**
- The test harness's PATH mirror ignored a failed symlink, then cached the partial mirror in `CARGO_TARGET_TMPDIR` for every later run. It now fails on the symlink (`tests/harness/mod.rs`), so a transient error never becomes a permanent "command not found".
