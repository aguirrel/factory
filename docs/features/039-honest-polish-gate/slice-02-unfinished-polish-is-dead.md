# Slice 02 — Unfinished polish counts as died

**Source**: [`prd.md`](prd.md) → §4 FR-2. **Depends on**: — (independent of 01 and 04; slice 03 depends on this one because both rewrite the polish loop in `src/closeout.rs` and add tests to `tests/closeout.rs`)
**Created**: 2026-12-22

**Progress**: Built `status: false` on polish steps in `tests/stubs/claude`; added `unfinished` and `DeadWorker` cause handling in `src/closeout.rs` for both the polish loop and `settle_orphan`, reset the polish lane (and cleared stale `pr-body.md`) when the prior polish worker settled dead, dropped the template-retro half of `stand_ins` (leaving `ship`'s stand-in untouched), and extended the `POLISH_DIED` block body; added `unfinished_flags_missing_status_or_done_without_retro` and 4 `polish_worker_that_ends_its_turn_*` tests, rewrote the 2 authorized stand-in tests, and updated `polish_and_ci_fix_respawns_keep_their_lane_edits` (AD-2). Inner loop: 3 runs, 1 slice-caused red (`clippy::filter_next`), 7 min (`cargo fmt`, `cargo clippy --all-targets -- -D warnings`, 563/563 lib tests, 53/53 `tests/closeout.rs` tests, and all other suites green; `tests/preflight.rs` and `tests/worker.rs` hit the untouched host-`codex`/worker-`git`-shim failures assigned to slice 01 in `BLOCK-1`). Deliberate reds (restored and green after):
- `unfinished_flags_missing_status_or_done_without_retro`: panicked on `unfinished(&no_status, ..).is_some()` with `unfinished` returning `None`.
- `polish_worker_that_ends_its_turn_without_status_respawns_on_reset_lane`: failed `polish_spawned.len()` (`1 != 2`) with `unfinished` returning `None`.
- `polish_worker_that_ends_its_turn_twice_blocks_and_never_ships`: panicked on `body.contains("return block")` with the `POLISH_DIED` body reverted.
- `polish_worker_that_ends_its_turn_without_retro_respawns_without_stand_in`: failed `polish_spawned.len()` (`1 != 2`) with `unfinished` returning `None`.
- `polish_worker_that_ends_its_turn_as_orphan_settles_dead_and_respawns`: failed `polish_spawned.len()` (`1 != 2`) with `unfinished` returning `None`.
- `a_retro_the_polish_worker_left_out_is_a_flagged_stand_in`: failed `polish_spawned.len()` (`1 != 2`) with `unfinished` returning `None`.
- `a_polish_worker_that_wrote_neither_gets_both_flagged`: failed `polish_spawned.len()` (`1 != 2`) with `unfinished` returning `None`.
- `polish_and_ci_fix_respawns_keep_their_lane_edits`: spawn 2 saw `dropped-polish.txt` (`exit 65`) and parked instead of finishing with `fresh` reverted to `attempt == 1`.
Deviations: updated unlisted `tests/closeout.rs::polish_and_ci_fix_respawns_keep_their_lane_edits` to assert dead-polish lane reset (AD-2, `decide`); cleared stale `pr-body.md` on `fresh` polish spawn. Prove row FR-2 left for the checkpoint.
- Checkpoint 1 evidence (FR-2): `cp-1/FR-2/gate-transcript.txt`

**Slice**: A polish worker that returns a result with no `STATUS:` line, or `STATUS: done` with no `retro.md` in the lane, is settled dead and never lands: not in the live loop, not through `settle_orphan` after a driver restart, and not through the next worker's commit, because the respawn gets a reset lane. The existing respawn-once and block-after-two path does the rest. The polish landing stops writing a template retro; a missing PR body alone keeps its flagged stand-in. The contract text is slice 04; the closeout gate is slice 03.

## Current code / environment

- **The polish loop's exit handling** (`src/closeout.rs:290-378`): new block → `Parked` (`:290-321`); rate limit → pause, `continue` (`:322-340`); `exit.summary.is_dead()` → `settle_dead`, `continue` (`:341-344`); a `status_hint` present → store `FINDINGS`, emit `PolishFindingsMissing` when absent (`:345-358`); then `ingest_findings_jsonl`, `land_here`, `settle(.., Done)`. The unfinished check goes after the dead check and before findings ingestion.
- **`status_hint`** is `StatusHint::from_result` on the result text, for every provider (`src/stream.rs:119-134`, set at `:407` and `:1185`). `None` means no `STATUS:` line.
- **Death counting**: `mine(w)` counts polish workers spawned after the last answer; `w.died()` reads `WorkerOutcome::counts_as_death` (`src/run.rs:185-190`). `DEATH_CAP` reached → the "Two polish workers died" block (`src/closeout.rs:189-227`, title const `POLISH_DIED` at `:45`). Its body says "exited without a result or a block" — extend it to name "or ended its turn without its return block or `retro.md`".
- **`settle_dead`** (`src/closeout.rs:2792-2821`) settles `Dead`, emits `WorkerDead`, adds a "Dead {what} worker" note with "with no result". Give it the cause, so an unfinished worker's note says what was missing.
- **The trap — the lane is not reset on respawn**: `prepare_lane(run, lane, attempt == 1, out)` (`src/closeout.rs:230`) → `open_lane` resets only when `fresh` (`src/scheduler.rs:811-821`). Attempt 2 builds on the dead worker's tree, so its edits and its `retro.md` land in the second commit. Reset whenever the previous polish worker in `mine` settled dead (died or unfinished). A rate-limited respawn keeps today's behaviour.
- **The orphan path**: `settle_orphan` (`src/closeout.rs:~2500-2631`) lands a polish worker of an earlier driver whenever `summary` is not dead and it has a lane (`:2559`). Apply the same unfinished check there for `w.role == "polish"`: unfinished → settle `Dead`, emit `WorkerDead`, return `Ok(None)` so the closeout spawns a fresh worker.
- **The retro check reads the lane**: `{lane_dir}/{board.dir}/retro.md`, the same path `stand_ins` uses (`src/closeout.rs:682-686`).
- **Stand-ins**: `stand_ins` (`src/closeout.rs:682-708`) writes the template retro (drop that half) and the fallback PR body (keep), then `flag_body`. `PolishBefore::before_land` calls it (`:718-720`). `ship` keeps its own retro stand-in (`:1372-1380`) — PRD §10, do not touch it.
- **Tests that change** (in PRD `authorized_tests`): `tests/closeout.rs::a_retro_the_polish_worker_left_out_is_a_flagged_stand_in` (`:901-946`) and `a_polish_worker_that_wrote_neither_gets_both_flagged` (`:967-986`) now describe a respawn, not a stand-in. `a_pr_body_the_polish_worker_left_out_is_a_flagged_stand_in` (`:949-965`) must stay green unchanged. `stood_in_run` (`:869-892`) runs a one-step plan.
- **The stub**: `tests/stubs/claude` polish outcome (`:383-447`) always returns `STATUS: done`; `skip` drops `retro`, `body`, `findings`; files in `touched` are written `polished by spawn ${n}`. Add a polish option that returns the result with no `STATUS:` line (and, for the marker, a `touch` list or reuse of `touched` with a distinct file per spawn). Document it in the header comment (`:50-58`).
- **Not handled: blocking the owner at once / keeping stand-ins** — PRD §4, losing options. Do not add a flag for either.

## Tasks

### 1. Stub: a polish worker that ends its turn early — high — blocked by: —
**Source**: §8 QA plan, seed state: "The stub needs one new polish option: return a result with no `STATUS:` line."

`tests/stubs/claude`: a polish step key (e.g. `status: false`) that emits the result without the `STATUS:` line and without the assistant `STATUS: done` text, and a per-spawn marker file so a test can tell spawn 1's tree from spawn 2's. Update the header comment.

**Acceptance:** used by task 2's tests; a stub step without the key behaves exactly as today (every existing closeout test stays green).

### 2. Unfinished polish settles dead and never lands — high — blocked by: 1
**Source**: §4 FR-2: "the polish loop treats either of these as an unfinished worker: (a) the result has no `STATUS:` line … (b) the status is `done` and `{feature dir}/retro.md` is missing in the lane. An unfinished worker is settled as `WorkerOutcome::Dead` … Its edits never land … The worker that follows an unfinished or dead polish worker gets a lane reset to the feature tip … `settle_orphan` applies the same two checks."

`src/closeout.rs`: one `fn unfinished(summary, lane_dir, board) -> Option<&'static str>` (the cause), used by the polish loop after the dead check and by `settle_orphan` for polish workers. Route both to `settle_dead` with the cause. Reset the lane on the spawn after a dead polish worker. Drop the template-retro half of `stand_ins`. Extend the `POLISH_DIED` block body.

**Acceptance:** tests in `tests/closeout.rs` named `polish_worker_that_ends_its_turn_*`:
- a no-`STATUS:` spawn 1 then a normal spawn 2 → `events.jsonl` has two `polish_spawned` and one `worker_dead`; the run ships; the single `fix(001): polish review fixes` commit holds spawn 2's files and not spawn 1's marker.
- two no-`STATUS:` spawns → a log block titled "Two polish workers died" whose body names the missing return block; no `shipped` event.
- `skip: ["retro"]` on spawn 1 then a normal spawn 2 → same as the first case, and no `template_stand_in` event with `what = "retro"`.
- a driver killed after a no-`STATUS:` worker exits and before it lands → the resumed driver settles it dead, spawns a fresh one, and the commit does not hold the marker.
The two authorized stand-in tests are rewritten to the respawn behaviour; `a_pr_body_the_polish_worker_left_out_is_a_flagged_stand_in` passes unchanged.

### 3. Verify — medium — blocked by: 2
`cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test -q` _(the inner loop; the full gate runs at this slice's checkpoint)_

**Acceptance:** inner loop green, one commit.

### 4. Prove — at the checkpoint — blocked by: 3
§8 QA plan row **FR-2**: run `cargo test --test closeout polish_worker_that_ends_its_turn`, the transcript showing no-STATUS and no-retro workers respawn on a reset lane, then block, and never land, including through a driver restart.

**Acceptance:** after the checkpoint, the FR-2 row has its transcript in this slice's Progress.

**Code-review fixes (2026-12-22).**
- `unfinished()` let `STATUS: failed` without `retro.md` land as a finished polish. Any status but `blocked` without a retro now counts as unfinished (AD-5), with a unit case.
- The "Two polish workers died" block still told the owner to fix the environment, which is wrong for a worker that ended its turn early. Its Happened line points at the `Dead polish worker` notes for the cause, and option 1 and the recommendation cover both cases.
- The two-deaths test asserted strings that are fixed text in the block body. It now asserts each `Dead polish worker` note ends with the no-`STATUS:` cause.
- Ship's template-retro stand-in, kept for the `proceed` path, had lost its only integration test. `proceed_past_dead_polish_workers_flags_both_template_stand_ins` now pins the `retro` and `pr_body` events, the template retro and the combined "Template stand-ins:" line.
- Prune: removed `a_retro_the_polish_worker_left_out_is_a_flagged_stand_in` (covered by `polish_worker_that_ends_its_turn_without_retro_respawns_without_stand_in`, which asserts the same and the note's cause) and `a_polish_worker_that_wrote_neither_gets_both_flagged` (its dead no-retro half is covered by the same test, the body flag and relay by `a_pr_body_the_polish_worker_left_out_is_a_flagged_stand_in`, the combined line by the new proceed test). Both were in `authorized_tests`, and their names described behaviour they no longer asserted.
