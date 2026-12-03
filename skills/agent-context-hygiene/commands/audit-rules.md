---
description: Audit workspace Rules, Skills, and MCP overhead to cut always-on token usage below 3K
---

Follow `agent-context-hygiene` (Workflow 2: Rules, Skills & MCP Overhead Audit).

Audit all loaded rule files (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.cursor/rules/*.mdc`, `.agents/rules/*`) and active MCP servers in this workspace. Present a table with approximate token sizes and a concrete migration plan (Keep Always-On vs. Move to Skills vs. Scope by Glob/Path vs. Deduplicate) before editing any files.
