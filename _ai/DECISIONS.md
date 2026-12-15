# Decisions Log (append-only)

### [2026-12-15] Keep FOC optimizations behavior-preserving and low-risk
- **Choice:** Only algebraically equivalent rewrites (shared subexpressions, squared comparisons instead of `sqrtf`/`fabsf`, multiplying by a scale factor once instead of dividing twice). The one exception is a clear logic bug fix.
- **Why:** The code runs in the motor control ISR. Changes that alter control behavior need hardware validation, and this work had no toolchain or hardware available.
- **Alternatives Rejected:** Rewriting fast math (atan2, sincos), restructuring the ISR, and fixed-point conversion. Higher payoff, but higher risk.

### [2026-12-15] Treat `>=` observer-type checks in saturation compensation as a bug
- **Choice:** Changed `foc_observer_type >= X` to `== X` for the four lambda-comp observer types in `motor/foc_math.c`.
- **Why:** With the enum ordering in `datatypes.h`, `>=` also matched `FOC_OBSERVER_MXV` (4), which has no `lambda_est` adaptation, so the inductance was scaled by a stale `lambda_est`.
- **Alternatives Rejected:** `>= FOC_OBSERVER_ORTEGA_LAMBDA_COMP && != FOC_OBSERVER_MXV`. It is more fragile if new enum values get added.

### [2026-12-15] Use an `_ai/` folder for cross-session handoff
- **Choice:** Keep project memory in `_ai/HANDOFF.md`, `_ai/DECISIONS.md` and `_ai/LOG.md`, committed to git, with protocol rules in `CLAUDE.md`, `AGENTS.md` and `.agent/rules/memory.md`.
- **Why:** Cloud sessions are temporary, and the user works across machines and AI tools.
- **Alternatives Rejected:** Tool-specific memory features, which don't carry over between tools or machines.
