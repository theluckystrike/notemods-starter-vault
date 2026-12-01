---
type: sprint-task
sprint: S100
status: In Progress
priority: P1
estimate_hrs: 6
assignee: Sam Rivera
due_date: 2026-12-04
tags:
  - sprint/search
  - mcp
---

# SPRINT-101 Local BM25 Index

Build an incremental heading-block tokenizer so edited Markdown notes re-index in under 15 milliseconds without rebuilding the full vault cache.

## Acceptance checklist

- [x] Preserve fenced code blocks as atomic tokens.
- [ ] Index `.base` filter expressions alongside Markdown headings.
- [ ] Add deterministic tie-breaking by file path and block offset.

Related research note `[[BM25-Hybrid-Retrieval-2024]]`.
