## Project Memory Protocol (`_ai/`)
This project syncs across multiple machines (macOS/Windows) and AI tools (Claude, Codex, Antigravity). The `_ai/` folder is the single source of truth for session continuity.

1. **Session Start:** Before proposing changes or writing code, read `_ai/HANDOFF.md` and `_ai/DECISIONS.md`. Briefly confirm where the project left off (2–3 lines) and check `_ai/LOG.md` only if deeper history is needed.
2. **Continuous Updates:** Automatically update `_ai/HANDOFF.md` and prepend a short entry to `_ai/LOG.md` whenever:
   - A meaningful milestone, feature, fix, or design iteration is completed
   - A key architectural, hardware, or workflow decision is made (also append to `_ai/DECISIONS.md`)
   - Work pauses on a blocker or open question
   - The user says `handoff`, `save state`, or `wrap up`
3. **Formatting & Safety Rules:**
   - Always use relative paths (never OS-specific absolute paths).
   - Keep `_ai/HANDOFF.md` pruned and under 150 lines—move old details to `_ai/LOG.md` instead of letting `HANDOFF.md` grow indefinitely.
   - Never delete entries from `_ai/DECISIONS.md` or `_ai/LOG.md`.
   - Do not modify existing project `.md` reference docs unless explicitly asked; link to them from `_ai/HANDOFF.md`.
   - If you detect a sync conflict file (e.g., `*.sync-conflict*` inside `_ai/`), alert the user and offer to merge it cleanly before continuing.
