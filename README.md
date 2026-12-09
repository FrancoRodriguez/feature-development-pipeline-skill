# 🚀 Feature Development Pipeline Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Google Antigravity](https://img.shields.io/badge/Agentic_AI-Google_Antigravity-4285F4.svg)](https://github.com/FrancoRodriguez/feature-development-pipeline-skill)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/FrancoRodriguez/feature-development-pipeline-skill/pulls)

A structured, **8-phase multi-agent software engineering pipeline** (plus companion `git-worktree` isolation and `agent-context-hygiene` skills) for agentic AI coding assistants (**Google Antigravity**, **Cursor**, **Claude Code**, **Windsurf**, **Grok Build**, **AGY CLI**).

It combines **pre-write Git worktree isolation**, **seam-driven specifications with mandatory human gates**, **parallel semantic graph exploration + assertion-first TDD**, **adversarial Red Team stress-testing**, **independent Tech Lead code review**, **pre-commit `DOCS-SYNC` verification**, and a **subagent-driven marketing-worthiness gate** with explicit human approval.

---

## 🌟 Key Capabilities

* **🌳 Pre-Write Git Worktree Isolation (`git-worktree`)** — Cuts a dedicated `../<repo>-wt-<slug>` worktree before writing a single stub or test, bootstraps untracked stack files (`.env`, `master.key`, `node_modules`), prevents branch collisions across parallel sessions, and sweeps stale merged worktrees (> 7 days).
* **🧭 Explicit Tiered Model Routing** — Routes frontier models (`pro`) to architecture specs, adversarial Red Team, and independent code review; fast models (`flash`) to TDD/implementation loops (with 2-bounce escalation); and lightweight models (`flash_lite`) to read-only codebase graph exploration.
* **🧹 Cross-Agent Context & Session Hygiene (`agent-context-hygiene`)** — Prevents context rot and token bloat across Cursor, Antigravity, Claude Code, and Windsurf with one-ticket-per-session isolation, `< 3K` always-on rules budgets, surgical subagent briefs, `/handoff` session splitting, and `/audit-rules` overhead audits.
* **📋 Phase 1 & 2: Grill-Me Spec, Seams & Mandatory User Gate** — Defines public contract seams, `Touch` paths, and explicit Non-Goals before pausing for human approval.
* **🧪 Phase 3: Parallel Graph Exploration + Assertion-First TDD Red** — Maps downstream callers/subclasses concurrently while creating minimal seam stubs so new specs fail **on behavioral assertions**, never on missing imports or `NameError`.
* **💻 Phase 4: TDD Green, Separate Refactor & Visual UI Check** — Enforces Deep Modules, repository-only data access, separate Green vs. Refactor moves, browser visual checks for UI work, full consumer suites, and test file type-checking (`tsc --noEmit`).
* **🥊 Phase 5: Adversarial Red Team Gate** — Attacks multi-tenant isolation, race conditions, malformed inputs, N+1 queries, and 429/504 failure modes with reproducing failing specs.
* **🛡️ Phase 6: Independent Tech Lead Review & `DOCS-SYNC` Gate** — Fresh-context review verifying empirical suite execution counts (zero silent skips), `DOCS-SYNC: PASS` across `AGENTS.md` / skills / ADRs, and defect **class** recording on bugfixes.
* **🔀 Phase 7: Explicit Staging, Safe PR Handoff & Worktree Sweep** — Enforces `git add <paths>` (never `git add .`), clean commit messages without AI trailers, strict no-auto-merge guardrails, and stale worktree cleanup prompts.
* **📣 Phase 8: Marketing Worthiness Subagent & Human Approval Gate** — Automatically evaluates whether shipped user-facing features merit a launch post or organic campaign via a read-only `flash` subagent (`MARKETABLE: YES | NO`, accurate feature boundaries, `<= 125`-char hook, privacy check), then pauses for human Yes/No confirmation before delegating creative rendering and `pending_approval` draft staging (never auto-publishing).

---

## 🔄 Pipeline Architecture

```mermaid
graph TD
    A["User /feature Request"] --> B["Phase 1: Spec, Non-Goals, Seams & Worktree Plan"]
    B --> GATE{"Phase 2: Mandatory User Approval Gate"}
    GATE -- "Revise Scope" --> B
    GATE -- "Approved" --> WT["Phase 3.0: Git Worktree Isolation (../repo-wt-slug)"]
    WT --> P1["Phase 3A: Graph Explorer (Caller & Consumer Map)"]
    WT --> P2["Phase 3B: Test Engineer (Seam Stub + Failing Assertion)"]
    P1 --> D["Phase 4: Developer (TDD Green -> Separate Refactor + UI Check)"]
    P2 --> D
    D --> RT["Phase 5: Adversarial Red Team Gate"]
    RT -- "Exploit Repro Spec" --> D
    RT -- "Passed" --> CR["Phase 6: Independent Tech Lead Review + DOCS-SYNC Gate"]
    CR -- "Rejected / Drift" --> D
    CR -- "Approved" --> G["Phase 7: Explicit Commit, PR Draft/Open, Class Memory & Worktree Sweep"]
    G --> MKT["Phase 8: Marketing Evaluator Subagent (flash) -> Human Approval Gate"]
    MKT -- "Approved" --> MKT_DRAFT["Phase 8B: Marketing Producer Subagent (Pending Draft Only)"]
```

---

## 📦 Installation

### Option 1: Google Antigravity (Global User Skills)

```bash
mkdir -p ~/.gemini/config/skills/feature-development-pipeline \
         ~/.gemini/config/skills/git-worktree \
         ~/.gemini/config/skills/agent-context-hygiene
cp SKILL.md ~/.gemini/config/skills/feature-development-pipeline/SKILL.md
cp skills/git-worktree/SKILL.md ~/.gemini/config/skills/git-worktree/SKILL.md
cp skills/agent-context-hygiene/SKILL.md ~/.gemini/config/skills/agent-context-hygiene/SKILL.md
```

### Option 2: Cursor / Grok Build (Personal Skills + Slash Commands)

```bash
mkdir -p ~/.cursor/skills/feature-development-pipeline \
         ~/.cursor/skills/git-worktree \
         ~/.cursor/skills/agent-context-hygiene \
         ~/.cursor/commands
cp SKILL.md ~/.cursor/skills/feature-development-pipeline/SKILL.md
cp skills/git-worktree/SKILL.md ~/.cursor/skills/git-worktree/SKILL.md
cp skills/agent-context-hygiene/SKILL.md ~/.cursor/skills/agent-context-hygiene/SKILL.md
cp skills/agent-context-hygiene/commands/*.md ~/.cursor/commands/
```

### Option 3: Repository-Local Skills (Cursor, Claude Code, Windsurf, Antigravity)

```bash
mkdir -p .agents/skills/workflow/feature-development-pipeline \
         .agents/skills/tooling/git-worktree \
         .agents/skills/workflow/agent-context-hygiene
cp SKILL.md .agents/skills/workflow/feature-development-pipeline/SKILL.md
cp skills/git-worktree/SKILL.md .agents/skills/tooling/git-worktree/SKILL.md
cp skills/agent-context-hygiene/SKILL.md .agents/skills/workflow/agent-context-hygiene/SKILL.md
```

---

## 📂 Repository Contents

* [`SKILL.md`](SKILL.md) — 8-Phase Multi-Agent Feature Development Pipeline, Model Routing table, Session Hygiene guardrails & Marketing Worthiness Gate.
* [`skills/git-worktree/SKILL.md`](skills/git-worktree/SKILL.md) — Companion Git Worktree lifecycle, stack bootstrap, and stale-worktree cleanup skill.
* [`skills/agent-context-hygiene/SKILL.md`](skills/agent-context-hygiene/SKILL.md) — Multi-agent context hygiene, Rules/MCP overhead audits, tiered model routing, and clean session handoffs.
* [`skills/agent-context-hygiene/commands/`](skills/agent-context-hygiene/commands/) — Reusable `/handoff` and `/audit-rules` slash-command templates.
* [`LICENSE`](LICENSE) — MIT License.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
