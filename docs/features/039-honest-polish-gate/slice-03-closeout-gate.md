# Slice 03 — Closeout gate before ship

**Source**: [`prd.md`](prd.md) → §5 FR-3. **Depends on**: 02 (same files: both rewrite the closeout flow in `src/closeout.rs` and add tests to `tests/closeout.rs`; 02's stub option and landing rules are what this slice's tests build on)
**Created**: 2026-12-22

**Highest risk.** This slice changes the signature of the checkpoint gate runner and adds events between `polish_done` and `shipped`, which 13 event-order tests pin. Checkpoint behaviour must not move.

**Progress**: Built `GateSite` (`Checkpoint(u32)` | `Closeout`) and generalized `checkpoint::gate_once` (`pub(crate)`), optional `site` on `EventKind::{GateRun, GateStarted, GateCached}` and `ActiveGate`, `"closeout"` labels in `src/live/{gate,now,label}.rs`, `src/cli/status.rs`, `src/events.rs`, and `reap_active_gate`; added `closeout_gate` in `src/closeout.rs` between `polish` and `ship` whenever `!shipped` (running `gate`, then `final` when declared, with `trust_red = false`, parking on `Closeout gate red on the polish tip` in phase `pr` with no ship and no push); added `gate_run_serialises_site_for_closeout_and_omits_it_for_checkpoint`, `closeout_gate_events_label_as_closeout_instead_of_gate_zero`, `checkpoints_line_labels_closeout_gate_as_closeout`, and 3 `closeout_gate_*` integration tests in `tests/closeout.rs`; updated the 16 affected authorized tests plus 2 unlisted tests (`a_final_command_runs_only_when_every_slice_is_done`, `wait_relays_the_block_the_still_running_line_the_dead_driver_and_the_end`, logged as AD-3). Inner loop: 1 run, 0 red, 3.3 min (`cargo fmt`, `cargo clippy --all-targets -- -D warnings`, `cargo test -q` all green — 567 lib tests and all integration targets). Deliberate reds (restored and green after):
- `events::tests::gate_run_serialises_site_for_closeout_and_omits_it_for_checkpoint`: panicked at `src/events.rs:740` with `"site":null` when `skip_serializing_if` was removed from `GateRun::site`.
- `closeout_gate_red_parks_before_ship_and_answer_reruns_and_ships`: timed out waiting for `closeout_blocked` (run shipped and finished without gating) with `closeout_gate` short-circuited to `Ok(None)`.
- `closeout_gate_unchanged_polish_tip_uses_cache_and_writes_closeout_row`: panicked on `closeout_rows.len()` (`0 != 1`) with `closeout_gate` short-circuited to `Ok(None)`.
- `closeout_gate_final_red_blocks_naming_final_command`: timed out waiting for `closeout_blocked` (run shipped and finished without running `final`) with `closeout_gate` short-circuited to `Ok(None)`.
Deviations: updated 2 unlisted pre-existing tests whose assertions contradicted FR-3 (AD-3, `decide`). Prove row FR-3 left for the checkpoint.
- Checkpoint 2 evidence (FR-1): `cp-2/FR-1/gate-transcript.txt`
- Checkpoint 2 evidence (FR-2): `cp-2/FR-2/gate-transcript.txt`
- Checkpoint 2 evidence (FR-3): `cp-2/FR-3/gate-transcript.txt`
- Checkpoint 2 evidence (FR-4): `cp-2/FR-4/gate-transcript.txt`

**Slice**: Between polish and `ship`, the driver resets a lane to the feature tip and runs `gate`, then `final` when declared, through the checkpoint's gate runner generalised to a site. Green → ship. Red → no ship, no push, a block; an answer re-runs the gate. A closeout run writes a `gates` row with `kind = "closeout"` and `checkpoint` NULL.

## Current code / environment

- **Closeout flow**: `closeout::run` (`src/closeout.rs:57-139`): `polish` if not polished (`:120-122`), `ship` if not shipped (`:124-126`), `open_pr`, then `ci_local` or `watch_ci`. `polished` is true once a `PolishDone` event exists or the board is shipped or polish was answered `proceed` (`:79-85`). The new step sits between `polish` and `ship`, runs whenever `!shipped`, and so also runs on a resume that enters at ship.
- **The runner is checkpoint-shaped**: `gate_once(run, lane, env, gate, n, trust_red, out)` (`src/checkpoint.rs:725-858`): attempts counted per `checkpoint == Some(n)` (`:734-740`); `tree_key` cache (`:741-746`), cached hit inserts a `gates` row `source: "driver"`, `kind: "checkpoint"`, `cached: true` (`:752-766`) and emits `GateCached { n, .. }`; a real run emits `GateStarted { n, .. }`, writes `gates/{n}-{attempt}.log` (`:797-799`), inserts the row, emits `GateRun { n, .. }` (`:903`). Give it a site, `Checkpoint(n)` or `Closeout`: closeout rows say `kind = "closeout"`, `checkpoint` NULL, attempts counted over closeout rows, log `gates/closeout-{attempt}.log`.
- **How the checkpoint calls it**: `src/checkpoint.rs:108-160` — `prepare_lane(run, lane, true, out)` before each run, `gate` then `final` (only when `board.all_done`, via `docs.gate_final()`), each a separate `gate_once`. Mirror that order; closeout always runs `final` when declared.
- **Events carry `n` and nothing else**: `GateRun`, `GateStarted`, `GateCached` (`src/events.rs:132-156`). The trap: `src/events.rs:553-559` pins exact JSON for `GateStarted`, and consumers key on `n` (`src/live/gate.rs:87-89`, `src/live/now.rs:166-172`, `src/live/timeline.rs:49-81`, `src/cli/status.rs:587-599`). Add an optional site field with `#[serde(default, skip_serializing_if = …)]` so checkpoint events serialise exactly as today; closeout events carry it, and the live/status views label them "closeout" instead of "checkpoint 0".
- **The reaper** uses `run.state().active_gate`, not events (`src/checkpoint.rs:941-1000`); keep setting and clearing it the same way for a closeout run.
- **Blocks**: `block(run, &feature_dir, phase, title, body, out)` as the polish death block uses it (`src/closeout.rs:220-227`). The answer re-enters `closeout::run`; with `trust_red = false` a cached red re-runs.
- **`ci = local` text** (`src/closeout.rs:153`, `:1089`) stays as is (PRD §5).
- **Fixture gate**: `tests/fixture/gate.sh` takes its verdict from the first line of `scenario/gate`, green when empty, and appends one line per run to `scenario/gate.log` (`:18-33`). It never reads files in the tree. The stub polish writes `src/lib.txt` (`tests/stubs/claude:~437`), so in most closeout tests the tree changes and the closeout gate really runs.
- **Tests that change** (all in PRD `authorized_tests`): the 13 event-order tests that pin `polish_done` → `shipped`; `tests/metrics.rs::a_worker_inner_run_is_a_gates_row_with_source_worker` (driver rows 1 → 2, `gate_log` 1 → 2) and `report_prints_the_retro_keys_then_the_run_keys` (`gate_runs`); five `tests/checkpoints.rs` tests that count `gate_log()` lines. Update each to the new sequence or count; change nothing else in them.
- **Not handled: an automatic fix on a red closeout gate; shipping red by override** — PRD §10. The block's options are exactly the two in FR-3. Do not route to `fix_once`.

## Tasks

### 1. Give the gate runner a site — high — blocked by: —
**Source**: §5 FR-3: "That runner is checkpoint-shaped today … It takes a site instead, `Checkpoint(n)` or `Closeout`. A closeout run writes a `gates` row with `kind = "closeout"` and `checkpoint` NULL, counts its own attempts, and logs to `gates/closeout-{attempt}.log`. Its events carry the site … Checkpoint behaviour is unchanged; only the signature moves."

`src/checkpoint.rs`, `src/events.rs`, `src/live/{gate,now,timeline}.rs`, `src/cli/status.rs`: a `GateSite` enum, `gate_once` takes it (make it `pub(crate)`), the optional event field, and the "closeout" label in the views.

**Acceptance:** every existing `tests/checkpoints.rs` and `src/events.rs` test passes unchanged before task 2 lands (the checkpoint path is byte-identical); a unit test serialises a closeout `GateRun` with the site field and a checkpoint `GateRun` without it.

### 2. Run the gate on the tip between polish and ship — high — blocked by: 1
**Source**: §5 FR-3: "A new closeout step runs between polish and `ship` whenever the feature is not yet shipped … It resets a lane to the feature tip … runs `gate`, then `final` when declared … It does not trust a cached red … Green → `ship` as today. Red → no ship, no push. The run parks on a block, `Closeout gate red on the polish tip`, with `**Happened:**` (which command, the gate log path), `**Options:**` and `**Recommended:**`."

`src/closeout.rs`: a `closeout_gate(run, docs, board, out) -> Result<Option<Outcome>>` called after `polish` and before `ship` when `!shipped`. Lane: `closeout_lane(board)` via `scheduler::prepare_lane(.., true, ..)`. Red → `block(.., "pr", "Closeout gate red on the polish tip", body, out)` with the two options from FR-3, return its `Parked` outcome.

**Acceptance:** tests in `tests/closeout.rs` named `closeout_gate_*`:
- `scenario/gate` green for the checkpoint and `red` for the next run → a block titled "Closeout gate red on the polish tip" in `log.jsonl` naming `./gate.sh`; no `shipped` event; `gh_calls(&fx, "pr create")` is empty; no push.
- then the block answered with `scenario/gate` empty (green) → a `gates` row `kind = 'closeout'`, `red = 0`, then `shipped` and one `pr create`.
- a stub polish that touches nothing → one `gates` row `kind = 'closeout'`, `cached = 1`, and `scenario/gate.log` gains no line.
- `final` declared and red on the tip → the block names the `final` command and a red `kind = 'closeout'` row carries it.

### 3. Update the pinned sequences and counts — medium — blocked by: 2
**Source**: PRD §11: "13 of the 22 `authorized_tests` entries are event-order tests that pin `polish_done` → `shipped`. The closeout gate's events land between those two."

Update only the authorized tests listed above: insert the closeout gate events between `polish_done` and `shipped`, and bump the gate counts.

**Acceptance:** the full test suite is green; this slice's own diff under `tests/` touches only tests named in PRD `authorized_tests`, plus the new `closeout_gate_*` tests.

### 4. Verify — medium — blocked by: 3
`cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test -q` _(the inner loop; the full gate runs at this slice's checkpoint)_

**Acceptance:** inner loop green, one commit.

### 5. Prove — at the checkpoint — blocked by: 4
§8 QA plan row **FR-3**: run `cargo test --test closeout closeout_gate`, the transcript showing a red tip parks before ship with no push, the answer re-runs and ships, and an unchanged tip is a cached `kind = closeout` row.

**Acceptance:** after the checkpoint, the FR-3 row has its transcript in this slice's Progress.

**Code-review fixes (2026-12-22).**
- `CLOSEOUT_GATE_RED` sat under the comment for blocks whose `proceed` answer the driver reads. It now has its own line: any answer re-runs the gate.
- The `GateRun` doc comment gave the checkpoint log as `runs/<id>/gates/…` and the closeout log as `gates/…`. Both are run-dir relative, and the comment now says so.
