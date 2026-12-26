# Contributing

Thank you for helping maintain this multi-topic research reading list. Corrections,
missing papers, updated publication venues, code links, and improved categorizations
are welcome.

## Scope

Papers are organized into four primary research directories:

- `kgqa/` — Knowledge graph question answering (KGQA / KBQA), KG-RAG, graph reasoning,
  agentic KG exploration, KGQA datasets/evaluation, and temporal/open-world/trustworthy KGQA.
- `self-play/` — Self-play and self-evolving agents for search, reasoning, KG co-evolution,
  zero-data curriculum generation, and anti-co-cheating mechanisms.
- `ai-edu/` — Educational LLMs and tutoring agents, pedagogical alignment & RL, educational
  safety / anti-jailbreak / anti-leakage, character training & anti-sycophancy, and tutoring
  benchmarks / student simulation.
- `multimodal-agentic-search/` — Multimodal agentic search, RL-based visual retrieval,
  explicit multimodal KG-RAG (`mmkg-rag.md`), document multimodal GraphRAG (`mmgraph-rag.md`),
  knowledge-intensive VQA benchmarks, and surveys (`surveys.md`).

## Add a paper

1. Choose the single most relevant directory and section.
2. Add the paper in reverse chronological order using its first public release date (`YYYY-MM-DD`).
3. Link the arXiv identifier to `https://arxiv.org/abs/<id>` (or the canonical publisher /
   ACL Anthology / OpenReview / DOI page).
4. Keep “做了什么” and “没解决的问题” factual and concise. Prefer limitations explicitly
   stated by the authors; label your own inference when necessary.
5. Do not commit PDFs or other large binaries. Link to the canonical paper page, publisher
   page, code, or project page instead.
6. Check that the paper is not already listed under another title or version.

Standard row format:

```markdown
| YYYY-MM-DD | Paper ([YYMM.NNNNN](https://arxiv.org/abs/YYMM.NNNNN)) | Venue / arXiv | One-sentence contribution | One-sentence limitation or open question |
```

In the pull request, include a short explanation of the paper's relevance to the chosen track.

## Quality bar

- Prefer stable, canonical links and official code repositories.
- Do not describe acceptance at a venue unless it can be verified.
- Avoid promotional language and performance claims without context.
- Preserve the table structure and avoid broken local or external Markdown links.
- Run the repository link check when possible before submitting.

The `scripts/import_survey.py` utility is retained only as a legacy helper for the
original KGQA survey format. Routine additions should edit the corresponding track's
Markdown file directly.
