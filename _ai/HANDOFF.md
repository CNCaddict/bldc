# Project Handoff

## Project Goal & Overview
Fork of the VESC BLDC motor controller firmware (STM32F4, ChibiOS). Current focus: freeing MCU time in the
sensorless FOC loop and flux observers (run every ADC interrupt, ~10 kHz+) with safe, low-risk optimizations.

## Current Status
- Done: first optimization pass in `motor/foc_math.c` (commit `7a3e658` on branch `claude/optimize-foc-observers-eyers`, pushed to GitHub).
  - Fixed lambda-comp observer type check (`>=` → `==`), so `FOC_OBSERVER_MXV` no longer gets lambda saturation compensation.
  - Saliency adjustment uses squared comparisons (no `fabsf`).
  - MXV observer variants reuse flux terms and skip `sqrtf` unless clamping.
  - SVM `t_max` expression simplified.
- Not done: firmware not compiled or tested on hardware (cloud session has no ARM toolchain set up).
- Not done: no pull request opened yet.
- Note: `master` has only these `_ai/` handoff files. The FOC code changes are on `claude/optimize-foc-observers-eyers`, so check out that branch to continue the FOC work.

## Last Updated
2026-12-15 02:07 UTC (Claude Code, cloud session). Added the `_ai/` memory system and recorded the FOC optimization work.

## Active Blockers / Open Questions
- The `>=` → `==` fix changes behavior for users on `FOC_OBSERVER_MXV` with `SAT_COMP_LAMBDA` or `SAT_COMP_LAMBDA_AND_FACTOR`. Confirm this was really a bug (it looks like one).
- Saliency threshold went from `|id| > 0.1 || |iq| > 0.1` to `id² > 0.01 || iq² > 0.01`. This is equivalent.
- Needs a real build (`make <board>`) and a bench test before merging.

## Exact Next Steps
1. On a local machine: `git fetch origin && git checkout claude/optimize-foc-observers-eyers`, then build for your board.
2. Bench-test sensorless startup and high-ERPM running with each observer type you use. Compare against `master`.
3. Measure ISR time before and after (e.g. the FOC_PROFILE lines in `motor/mcpwm_foc.c`, or a GPIO toggle with a scope).
4. Possible next optimizations: `control_current()` in `motor/mcpwm_foc.c` (two `NORM2_f` sqrt calls per cycle, the `do_hfi` boolean chain), and squared-magnitude comparison in the low-flux guard at the end of `foc_observer_update()`.
5. Open a PR into the main branch once tested.

## Reference Docs
- `README.md`: VESC firmware overview, build instructions and toolchain setup.
- `CHANGELOG.md`: firmware release notes by version.
- `documentation/comm_can.md`: VESC CAN-bus communication modes and message formats.
- `hwconf/example/README.md`: example hardware config file for custom boards.
- `lispBM/README.md`: LispBM scripting extensions and VESC config parameter list.
- `blackmagic/README.md`: Black Magic Probe debugger support.
- `libcanard/README.md`, `imu/Fusion/README.md`, `imu/BMI160_driver/README.md`: third-party library docs.
- `SESSION_HANDOFF_SETUP.md`: the instructions that set up this `_ai/` system.

## Key Files & Artifacts
- `motor/foc_math.c`, `motor/foc_math.h`: observers (`foc_observer_update`), PLL, SVM, PID, field weakening.
- `motor/mcpwm_foc.c`: ADC interrupt handler (main FOC loop), `control_current()`, HFI, timer thread.
- `util/utils_math.h`, `util/utils_math.c`: fast sin/cos/atan2, LP-filter macros, truncation helpers.
- `datatypes.h`: config enums (observer types, sensor modes, saturation compensation modes).
- `motor/mcconf_default.h`: default motor and observer parameters.
