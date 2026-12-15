# Session Handoff & Local Memory Setup

> **How to use this file:** Drop `SESSION_HANDOFF_SETUP.md` into the top level of any project folder, then tell your AI assistant (Claude, ChatGPT/Codex, or Antigravity):
> **"Read and execute `SESSION_HANDOFF_SETUP.md`."**

## Instructions for the AI Assistant

Set up a local, cross-machine, cross-tool project memory system in this workspace so I can seamlessly resume work from any computer (macOS/Windows) using Claude, ChatGPT/Codex, or Antigravity.

### Strict Non-Destructive Rules (Read First)

* **Do NOT edit, move, rename, or delete** any existing `.md` files or notes anywhere in this project (including `README.md`, `/docs/`, or personal note folders). Treat all existing documentation as read-only reference material.

* **Link, don't duplicate:** Scan existing `.md` files to understand the project, then list their relative paths under a `Reference Docs` section in `_ai/HANDOFF.md` with a 1-line description of what each covers. Do not copy their contents into `_ai/`.

* **Safe config updates:** If `CLAUDE.md`, `AGENTS.md`, or `.agent/rules/memory.md` already exists, do **NOT** rewrite, reformat, or summarize existing lines—only append the new `## Project Memory Protocol` section at the very bottom, and show me the exact diff immediately after saving.

* **Stop on collision:** If an `_ai/` folder already exists, stop and ask me before changing anything inside it.

### Step 1: Create the `_ai/` Memory Directory

Inspect the current workspace first, then create these three plain-text files inside a visible `_ai/` folder:

1. **`_ai/HANDOFF.md`** — Current state only (keep concise, under 150 lines, overwritten in place):

   * **Project Goal & Overview** (2–3 lines)

   * **Current Status** (what works, what is in progress)

   * **Last Updated** (`YYYY-MM-DD HH:MM`, tool used, brief summary)

   * **Active Blockers / Open Questions**

   * **Exact Next Steps** (numbered, actionable, 1–5 items)

   * **Reference Docs** (relative paths to existing `.md` files/notes with a 1-line description each)

   * **Key Files & Artifacts** (relative paths only—never OS-specific paths like `/Users/...` or `C:\...`)

2. **`_ai/DECISIONS.md`** — Append-only log of important engineering, design, hardware, CAD, or architecture choices:

   * Format: `### [YYYY-MM-DD] Decision Title` → **Choice**, **Why**, **Alternatives Rejected**.

3. **`_ai/LOG.md`** — Append-only chronological session history (newest entry at the top):

   * Format: `## [YYYY-MM-DD HH:MM] — [Tool: Claude/Codex/Antigravity]` followed by 3–6 concise bullets covering what changed, files touched (relative paths), and any caveats.

Populate all three files with an initial baseline based on the files currently in this project.

### Step 2: Install Persistent Rules for All AI Tools

Create (or safely append to the bottom of, if the file already exists) the exact rule block below into all three locations:

* `CLAUDE.md` (project root)

* `AGENTS.md` (project root)

* `.agent/rules/memory.md`

```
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

```

### Step 3: Confirm Completion

Once all files are created and updated:

1. Show me the initial `_ai/HANDOFF.md`.

2. Confirm that no existing `.md` notes were modified.

3. Let me know if any existing `CLAUDE.md` or `AGENTS.md` files were appended to.