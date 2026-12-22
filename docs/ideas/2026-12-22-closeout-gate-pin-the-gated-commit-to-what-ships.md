---
title: "Closeout gate: pin the gated commit to what ships"
state: "open"
added: "2026-12-22"
origin: "PRD-039 polish"
---

The closeout gate (`closeout_gate` in `src/closeout.rs`) resets a lane to the repo HEAD (`scheduler::prepare_lane(.., true, ..)`, `open_lane` in `src/scheduler.rs`) and runs `gate`, then `final` after a second `prepare_lane`. It records no SHA. `ship()` and `open_pr` then commit and publish whatever HEAD is. A commit landing in the main checkout while the gate runs (owner, another tool) ships ungated, and `gate` and `final` can test different commits.

Fix sketch: capture `rev-parse HEAD` (or the code tree key from `gatecache::tree_key`) at the first reset, reuse it for `final`, and before `docs ship` compare the current code tree key against it; on mismatch loop back through the closeout gate (a cache miss re-runs it). The checkpoint has the same pattern; decide whether to share the fix. Found by the security pass, confidence 6/10, low.
