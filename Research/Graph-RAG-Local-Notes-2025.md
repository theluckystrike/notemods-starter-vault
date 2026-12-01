---
type: literature
author: Lin et al.
year: 2025
topic: Graph RAG
status: Reading
rating: 5
tags:
  - research/graph-rag
  - obsidian
---

# Graph RAG Local Notes 2025

Wikilinks inside personal vaults encode explicit semantic edges that automated entity extractors often miss. Traversing 1-hop and 2-hop backlinks around a top search hit pulls in definitions, architecture decisions, and related specs without blowing past context limits.

## Notes for implementation

- Track visited note paths in a set so circular links never loop.
- Enforce a hard token ceiling before appending 2-hop neighbors.
- Linked to `[[SPRINT-103-MCP-Token-Budget]]`.
