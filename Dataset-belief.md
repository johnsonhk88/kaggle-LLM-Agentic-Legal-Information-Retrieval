# LLM Agentic Legal Information Retrieval – Data Overview

[![Kaggle Competition](https://img.shields.io/badge/Kaggle-Competition-blue?logo=kaggle)](https://www.kaggle.com/competitions/llm-agentic-legal-information-retrieval)
**Task**: For each English legal question, retrieve and cite the correct Swiss federal legal sources (articles/provisions).  
**Metric**: Citation-level **F1** on a private test set.

## Dataset Summary

This dataset provides:
- A corpus of **Swiss federal legislation** (structured articles from the official Systematic Collection / SR – Recueil systématique)
- Labeled training examples pairing English questions → gold-standard citations
- Evaluation format examples

The data is adapted in part from public legal benchmarks (e.g. elements inspired by LEXam / legal reasoning datasets – CC BY 4.0 where applicable) and cleaned Swiss federal law texts from fedlex.admin.ch.

**Goal**: Build agentic LLM systems (ReAct, Plan-and-Execute, tool-calling, self-correction loops, etc.) that accurately identify and cite precise legal provisions.

## Files

The following files are available for download in the competition:

| File name              | Format    | Approx. Size | Description |
|------------------------|-----------|--------------|-------------|
| `corpus.jsonl` or `swiss_law_corpus.jsonl` | JSON Lines | ~50–150 MB | Full corpus of Swiss federal statutes. Each line is typically an article or paragraph with fields like: `sr_number` (e.g. "101"), `article` ("Art. 5"), `paragraph` ("2"), `text` (cleaned content), `title`, `chapter` etc. |
| `train.csv` or `train.jsonl` | CSV / JSONL | ~1–5 MB | Training set. Columns / keys usually include: `question_id`, `question` (English), `citations` (list of ground-truth citation strings, e.g. ["SR 101 Art. 8 para. 1", "SR 311 Art. 12"]), sometimes `reasoning` or annotator notes. |
| `test.csv`             | CSV       | small        | Public test questions (without labels). Contains `question_id`, `question`. Used to generate submission file. |
| `sample_submission.csv` or `sample_submission.jsonl` | CSV / JSONL | very small | Example submission format. Shows how to structure predictions: question_id + list of predicted citations (ordered or unordered depending on rules). |
| `swiss_law_index.parquet` / BM25 indices (optional community) | Parquet | varies | Some participants share pre-built BM25 / vector indices — not official, check discussions. |

→ Exact file names, number of rows, and column names → see the **Data** tab directly on Kaggle (some details evolve during competition).

## Data Characteristics

- **Language of questions** — English
- **Legal sources** — Swiss federal laws only (no cantonal law, no case law, no EU/international unless referenced in Swiss statutes)
- **Citation format** — Precise, e.g. `SR 220 Art. 184 para. 3 let. a` or `SR 101 Art. 7`
- **Number of train examples** — Typically 300–1,500 in similar legal IR comps (check actual count on page)
- **Agentic focus** — Encourages multi-step reasoning, tool use (search corpus, re-rank, verify), self-correction — classical dense/sparse retrieval alone usually underperforms
- **Annotation note** — Gold citations reflect domain-expert opinion (may include debatable or multiple valid citations)

## Important Notes & Rules

- External data allowed unless explicitly forbidden (check **Rules** tab — many LLM comps permit open weights, web search during inference, etc.)
- No internet access during evaluation (offline inference)
- Submissions judged on hidden private test set (prevents overfitting to public questions)
- Citation-level F1 treats each unique correct citation as a positive instance

## Recommended Usage

1. Load corpus → build index (BM25, dense embeddings with legal-tuned models like Voyage-law, stella_en, etc.)
2. Start with simple RAG → evolve to agentic loops (LangGraph, LlamaIndex workflows, ReAct-style tools)
3. Use provided train set for few-shot examples, prompt engineering, or supervised fine-tuning of retriever/reranker

## Useful External Resources

- Swiss legislation (official source): https://www.fedlex.admin.ch/
- Citation format guide: https://www.fedlex.admin.ch/help (SR numbering system)

Happy hacking — build great legal agents! ⚖️🤖