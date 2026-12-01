---
type: sprint-task
sprint: S100
status: In Review
priority: P2
estimate_hrs: 5
assignee: Sam Rivera
due_date: 2026-12-03
tags:
  - sprint/mcp
  - tokens
---

# SPRINT-103 MCP Token Budget

Enforce hard token ceilings (8K, 32K, 128K, and 200K presets) when packing 1-hop and 2-hop backlink neighborhoods for Claude Code, Cursor, and Codex.

## Acceptance checklist

- [x] Drop lower-ranked blocks cleanly when the bundle hits the cap.
- [x] Report exact dropped block counts in the status bar.
- [ ] Verify cycle guard against circular wikilinks in `[[Graph-RAG-Local-Notes-2025]]`.
