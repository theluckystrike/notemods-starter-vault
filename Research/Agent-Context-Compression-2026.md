---
type: literature
author: Okafor and Sato
year: 2026
topic: Agent context budgets
status: Queued
rating: 4
tags:
  - research/mcp
  - agents
---

# Agent Context Compression 2026

Overloading an agent prompt with full-file dumps lowers answer accuracy and wastes tokens. Heading-aware block selection with explicit breadcrumb paths (`Note > H2 > H3`) preserves structure while cutting prompt size by more than half.

## Notes for implementation

- Strip secrets and API keys before emitting MCP tool payloads.
- Match output serialization to the client (`claude-xml`, `cursor-md`, or `codex-kv`).
