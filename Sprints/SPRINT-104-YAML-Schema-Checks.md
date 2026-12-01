---
type: sprint-task
sprint: S100
status: Done
priority: P2
estimate_hrs: 3
assignee: Alex Kim
due_date: 2026-11-30
tags:
  - sprint/hygiene
  - yaml
---

# SPRINT-104 YAML Schema Checks

Validate required frontmatter keys (`type`, `status`, `priority`, `due_date`) across the `Sprints/` folder so broken properties never silently vanish from Bases tables.

## Acceptance checklist

- [x] Flag missing required fields in a warning banner.
- [x] Offer atomic batch repair with single-step undo.
