---
name: agent-context-hygiene
description: >-
  Cross-agent operational skill (Cursor, Google Antigravity, Claude Code,
  Windsurf, Grok Build, AGY CLI) for keeping AI coding sessions fast, accurate,
  and token-efficient. Enforces one-ticket-per-session isolation, < 3K always-on
  rules budgets via progressive disclosure, tiered model routing, surgical
  subagent briefs, clean per-ticket session handoffs, and Rules/MCP overhead
  audits.
---

# Agent & Context Hygiene (Multi-Agent Skill)

Portable, agent-agnostic operating guide for preventing **context rot**, **token bloat**, and **subagent over-provisioning** across **Cursor**, **Google Antigravity**, **Claude Code**, **Windsurf**, **Grok Build**, and any multi-agent coding assistant.

---

## The 5 Laws of Agent & Context Hygiene

1. **One Ticket / Initiative per Session**: Never mix multiple unrelated tickets, PRs, or branches in a single mega-session. Open one session per ticket (paired with isolated `git worktree` checkouts when touching code).
2. **Always-On Rules Budget (< 3K Tokens)**: Global and always-on rules (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, Cursor User Rules / `alwaysApply: true`) are injected on **every turn and every subagent**. Keep them under ~3K tokens total; move workflows, checklists, and templates into on-demand **Skills** or path/glob-scoped rules.
3. **Explicit Tiered Model Routing**: Never burn frontier/Max models on mechanical checks. Route **Frontier/Max** models to architecture, complex debugging, Red Team, and critical code review; route **Fast/Lightweight** models to linters, test runners, `docs-sync`, checklists, and narrow read-only lookups.
4. **Surgical Briefs & Shallow Trees**: Pass exact file paths, worktree/branch scope, diff ranges, and done criteria to subagents so they do not re-read all rules and specs from scratch. Avoid nested subagents unless strictly required, and run simple deterministic CLI checks directly instead of spawning a subagent.
5. **Proactive Context Ceiling (55–60%)**: Model attention degrades well before 100% context utilization. Compact (`/compact`) or generate a structured handoff **before** crossing ~55–60% or before starting a new major phase.

---

## Workflow 1: Clean Session Handoff (Split or Reset a Long Session)

Use when a session exceeds ~55–60% context, mixes multiple tickets/PRs, or finishes a major phase.

1. **Stop spawning new subagents.** Let in-flight workers finish or pause them first.
2. **Emit one self-contained block per active ticket/initiative** containing ONLY:
   - **Git / Worktree state:** branch name, worktree path, latest commit or draft PR status, uncommitted files.
   - **Verified work:** exact tests, linters, or reviews already passed.
   - **Exact next step:** remaining concrete task and exact file paths to touch.
   - **Starter prompt (3–5 lines):** copy-pasteable prompt to resume in a fresh session immediately.
3. **Never dump raw logs or old chat history**; reference existing files, PRs, or artifacts instead.

### Handoff Output Template

```markdown
### Handoff: <TICKET-ID / Initiative>
- **Branch / Worktree:** `<branch>` at `<path>` (HEAD: `<sha>`, PR: `<url or draft/none>`, uncommitted: `<none or list>`)
- **Verified:** `<commands + pass counts>`
- **Next step:** <single concrete action> — touch `<file1>`, `<file2>`
- **Starter prompt:**
  > Continue `<TICKET-ID>` in `<worktree-path>` on branch `<branch>`. <1-2 sentences of current state>. Next: <exact task> and verify with `<command>`.
```

---

## Workflow 2: Rules, Skills & MCP Overhead Audit

Use when fixed context overhead (`Rules` + `Skills` + `MCP`) is high (e.g., > 5K tokens in Rules alone).

1. **Inventory all loaded instruction files** across the user's tool:
   - **Antigravity / Gemini:** `~/.gemini/config/AGENTS.md`, `~/.gemini/GEMINI.md`, workspace `AGENTS.md` / `GEMINI.md`, `.agents/rules/*`.
   - **Cursor / Grok Build:** User Rules, `.cursor/rules/*.mdc`, `AGENTS.md`.
   - **Claude Code:** `~/.claude/CLAUDE.md`, `CLAUDE.md`, `.claude/rules/*`.
   - Report line counts, scope (`always-on` vs. `glob` vs. `on-demand`), and approximate token size (`chars / 4`).
2. **Classify every section** before editing anything:
   - **Keep Always-On (< 3K tokens total):** universal invariants only (git safety, security boundaries, core repo conventions, high-frequency slash triggers).
   - **Move to Skills (Progressive Disclosure):** multi-step workflows, checklists, PR/docs/testing runbooks, and templates.
   - **Scope by Path / Glob:** rules that only apply to specific folders, languages, or domains (e.g., `docs/**`, `**/*.tsx`, `integrations/appfolio/**`).
   - **Delete / Deduplicate:** generic coding advice models already know, or rules duplicated between Rules and Skills.
3. **Audit MCP Servers:** flag enabled MCP servers unused in the current workspace — their tool definitions add fixed token overhead to every turn and every subagent.
4. **Present the migration plan** with estimated token savings and wait for explicit user approval before modifying files.

---

## Workflow 3: Cross-Agent Subagent Delegation & Model Tiering

Map each delegated role to the right model tier in your environment:

| Work Category | Antigravity (`Model`) | Cursor / Grok Build | Claude Code | Typical Tasks |
| :--- | :--- | :--- | :--- | :--- |
| **Mechanical / Verification / Narrow Read** | `flash_lite` / `flash` | Fast / Lightweight / Mini | Haiku | Doc linters, Jest/RSpec checks, `docs-sync`, diff summaries, narrow file/graph scans |
| **Standard Implementation / Focused Search** | `flash` | Mid-tier / Standard | Sonnet | Scoped edits, boilerplate, TDD red/green loops |
| **High-Stakes Reasoning / Audits** | `pro` / `inherit` | Frontier / Max | Opus | Architecture specs, complex debugging, Red Team, independent Code Review |

### Subagent Brief Checklist
- [ ] Include exact **worktree/directory path**, **file paths**, **diff scope**, and **done criteria**.
- [ ] Explicitly tell the subagent **not** to re-read workspace rules/specs already summarized in the brief.
- [ ] Use subagents for **intra-ticket parallelism only** — never to multiplex unrelated tickets in one parent session.
- [ ] Keep trees **shallow** (avoid subagents spawning subagents unless running a deliberate fan-out).
- [ ] Run simple deterministic CLI commands (linters, tests) directly rather than spawning a dedicated subagent.

---

## Portable Always-On Guardrail Snippet

Paste this 5-line block into your global `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, or **Cursor Settings → Rules → User Rules**:

```markdown
## Agent & Context Efficiency
- Keep one ticket, PR, or initiative per session; if a second unrelated ticket is introduced in a long chat, suggest opening a separate session (and offer a handoff).
- Use subagents for intra-ticket parallelism only, avoid nesting subagents unless strictly needed, and run simple deterministic checks (linters/tests) directly instead of spawning a subagent.
- Give subagents surgical briefs (exact file paths, diff scope, done criteria) so they do not re-read all rules/specs from scratch.
- Route mechanical/verification tasks (linters, tests, docs-sync, narrow reads) to faster/lighter models; reserve frontier/Max models for architecture, complex debugging, and critical code review.
- Proactively suggest compacting or a structured handoff before context exceeds ~55-60% or before starting a new major phase.
```
