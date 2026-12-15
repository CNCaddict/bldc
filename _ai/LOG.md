# Session Log (newest first, append-only)

## [2026-12-15 02:07] — [Tool: Claude]
- Set up the `_ai/` project memory system from `SESSION_HANDOFF_SETUP.md` (copied into the repo root).
- Created `_ai/HANDOFF.md`, `_ai/DECISIONS.md`, `_ai/LOG.md`, `CLAUDE.md`, `AGENTS.md` and `.agent/rules/memory.md` (all new; none existed before).
- No existing `.md` docs were modified.

## [2026-12-15 01:30] — [Tool: Claude]
- Reviewed the sensorless FOC and observer hot path: `motor/foc_math.c`, `motor/mcpwm_foc.c`, `util/utils_math.*`.
- Optimized `foc_observer_update()` (saliency, MXV variants) and `foc_svm()` `t_max`. Fixed the lambda-comp `>=` type-check bug.
- Commit `7a3e658` pushed to branch `claude/optimize-foc-observers-eyers`.
- Caveat: not compiled or hardware-tested (no ARM toolchain in the cloud session).
