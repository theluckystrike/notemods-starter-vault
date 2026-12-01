---
type: literature
author: Robertson and Zaragoza
year: 2024
topic: Information retrieval
status: Read
rating: 5
tags:
  - research/search
  - bm25
---

# BM25 Hybrid Retrieval 2024

Classic lexical scoring with heading boosts still beats dense embeddings on exact identifier lookup, error codes, and YAML property names. Pairing BM25 with lightweight TF-IDF cosine similarity keeps retrieval fast on laptops without GPU acceleration.

## Notes for implementation

- Boost heading matches over body text so section titles anchor the ranking.
- Keep fenced code blocks intact during tokenization to preserve exact symbol matches.
- See `[[SPRINT-101-Local-BM25-Index]]` for the active implementation task.
