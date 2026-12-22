---
title: "settle_orphan: check for a new block before settling an orphaned polish worker"
state: "open"
added: "2026-12-22"
origin: "PRD-039 polish"
---

The live polish loop checks `open_blocks` for a block the worker opened before anything else (`src/closeout.rs` polish loop, the `open_before` diff). `settle_orphan` has no equivalent: it never knew `open_before`. Before PRD-039 an orphaned polish worker that wrote `BLOCK-n` and returned without `STATUS:` landed its lane; now `unfinished()` settles it `Dead` with a "without a STATUS: return block" note beside the real block, and the worker row's outcome is wrong (`Dead`, not `Blocked`). The run still parks on the open block.

Fix sketch: in `settle_orphan`, look for an open block in phase `polish` logged after the worker's `polish_spawned` event, or record the block ids open at spawn on that event, and settle `Blocked` when one exists. Found by the second opinion, low.
