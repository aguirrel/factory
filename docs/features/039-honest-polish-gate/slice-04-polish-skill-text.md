# Slice 04 — Polish skill and contract text

**Source**: [`prd.md`](prd.md) → §6 FR-4. **Depends on**: — (text only: `skills/polish/SKILL.md`, `assets/contract-polish.md`, `tests/skills_bundle.rs`; no other slice writes them. Its text describes 01's flag and 02's rule, but its tests read only the text, so it builds in parallel)
**Created**: 2026-12-22

**Progress**: _(written as it lands — what was built, the gate numbers, what a review caught)_

**Slice**: The polish skill tells the worker to run `factory docs gate --run --full` and read its exit code, to wait for every reviewer before triage, and that ending a headless turn ends the session. The polish contract says a return without `STATUS:`, or `done` without `retro.md`, counts as a dead worker, and `RETRO: not written` is valid only with `blocked`.

## Current code / environment

- **§5 gate lines**: `skills/polish/SKILL.md:139-145` — "Run the gate:" / fenced `factory docs gate --full` / "prints it. Without the tool, or when it exits 1, use what `CLAUDE.md` / `AGENTS.md` / `.ai/guidelines/` names …". Keep the fallback sentence; change the command and "prints it".
- **§1 already gates on `/ux`**: `:48` ("Run no test and no fix in that checkout until the UX pass returns") and `:135` ("Fixes start after the UX pass returns"). The new paragraph adds waiting for every reviewer before triage and the headless rule; it does not restate those two lines.
- **Contract**: `assets/contract-polish.md:7-9` (**Do** list; `:9` "never background" for the inner loop) and the return block `:23-30`, whose `RETRO: written | not written: why` (`:27`) must become `written` with `done`, `not written: why` only with `blocked`.
- **The pin that changes**: `tests/skills_bundle.rs:730-734`, `polish_skill_runs_docs_gate_full`, asserts the unique passage `factory docs gate --full` (in PRD `authorized_tests`). `assert_unique_passage` is the helper for every new pin.
- **Lanes run the installed binary** (CLAUDE.md): this run's own polish worker reads the new §5 text, but the installed `factory` has no `--run` until release. The §5 fallback sentence covers that worker.
- **Not touched**: `skills/slice/SKILL.md` and `skills/lanes/SKILL.md` keep printing `--inner` (PRD §6). The UX-pass wording issues (#58, #47, #39, #38) are PRD §10 non-goals.

## Tasks

### 1. Polish §5 and §1 — high — blocked by: —
**Source**: §6 FR-4: "§5: 'Run the gate: `factory docs gate --run --full`. Its exit code is the verdict.' … §1, one paragraph: wait for every reviewer you started, including `/ux`, the security subagent and any fixer, before triage. In a headless run, ending your turn ends the session, so never end a turn on 'waiting on …'."

`skills/polish/SKILL.md`: rewrite `:139-145` and add the §1 paragraph after the reviewer-order paragraphs.

**Acceptance:** `tests/skills_bundle.rs`: `polish_skill_runs_docs_gate_full` (renamed to `polish_skill_runs_the_gate_with_run_full`) asserts the unique passage `factory docs gate --run --full`, and that `factory docs gate --full` no longer occurs; a new test asserts the unique passage "ending your turn ends the session".

### 2. Polish contract — high — blocked by: —
**Source**: §6 FR-4: "`assets/contract-polish.md`, one line under **Do**: the same wait rule, and 'a return without the `STATUS:` block, or `STATUS: done` without `retro.md`, counts as a dead worker'. The return block's `RETRO:` line reads `written` with `done`, and `not written: why` only with `blocked`."

`assets/contract-polish.md`: one **Do** line, and the `RETRO:` line of the return block.

**Acceptance:** a `tests/skills_bundle.rs` test asserts the unique passage "counts as a dead worker" in the contract, and that the return block's `RETRO:` line names `blocked` for `not written`.

### 3. Verify — medium — blocked by: 1, 2
`cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test -q` _(the inner loop; the full gate runs at this slice's checkpoint)_

**Acceptance:** inner loop green, one commit.

### 4. Prove — at the checkpoint — blocked by: 3
§8 QA plan row **FR-4**: run `cargo test --test skills_bundle polish`, the transcript showing the skill and contract carry the `--run --full`, headless-turn and dead-worker lines.

**Acceptance:** after the checkpoint, the FR-4 row has its transcript in this slice's Progress.
