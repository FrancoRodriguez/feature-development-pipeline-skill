---
description: Generate clean, per-ticket session handoffs to split or reset a long agent session
---

Follow `agent-context-hygiene` (Workflow 1: Clean Session Handoff).

Do not launch any new subagents. Summarize each active ticket, PR, or initiative into its own concise, self-contained block containing ONLY:
1. Branch / worktree and git status (commits, draft PR, uncommitted changes).
2. What is already verified (tests, linters, reviews).
3. Exact next step pending and exact file paths to touch.
4. A 3-5 line starter prompt ready to paste into a fresh session.
