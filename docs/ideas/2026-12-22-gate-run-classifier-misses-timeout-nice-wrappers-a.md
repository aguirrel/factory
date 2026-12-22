---
title: "Gate-run classifier misses timeout/nice wrappers around factory docs gate --run"
state: "open"
added: "2026-12-22"
origin: "PRD-039 polish"
---

`is_gate_run` in `src/metrics.rs` skips only `env`, `time` and `VAR=value` before looking for `factory docs gate … --run`. `timeout 1800 factory docs gate --run --full`, `nice factory docs gate --run` and `env -u X factory docs gate --run` fall through to `Kind::Run`, so no worker `gates` row is written. Low value until a retro shows workers wrapping the call; the fix is to skip `timeout [opts] DURATION`, `nice [-n N]` and `env` options before the program word, with a unit case each. Found by the second opinion, low.
