# LLM Agentic Legal Information Retrieval

[![Kaggle Competition](https://img.shields.io/badge/Kaggle-Competition-blue?logo=kaggle)](https://www.kaggle.com/competitions/llm-agentic-legal-information-retrieval)
[![Open for everyone](https://img.shields.io/badge/Open_for_everyone-brightgreen)](#)

**Retrieve the right Swiss legal sources for each English legal question.**  
Optimize **citation-level F1** score on a hidden test set.

## Overview

This competition challenges participants to build an **LLM-powered agentic legal information retrieval system** specialized for **Swiss law**.

- Given an **English legal question**
- The system must retrieve and cite the most relevant articles / provisions from Swiss federal legislation
- Emphasis on **agentic** behavior: LLMs that can reason, use tools, iterate, self-correct, etc.
- Goal: highest possible **citation-level F1** on private test questions

Most legal IR tasks still rely on classical methods — this competition explores how far **modern agentic LLM systems** can go in a real legal domain with precise citation requirements.

## Timeline

(Timeline not fully visible in public snippets — check the official page for exact dates)

- Competition likely started in late 2025 / early 2026
- Typical Kaggle legal/LLM competitions run 2–4 months

→ Visit the [official timeline tab](https://www.kaggle.com/competitions/llm-agentic-legal-information-retrieval/overview) for current status, deadline, and prize distribution date.

## Evaluation

**Metric**: Citation-level **F1 score**

- Treats each correct article citation as a binary classification problem
- Precision = relevant citations returned / total citations returned
- Recall = relevant citations returned / total relevant citations (ground truth)
- Final score = harmonic mean (F1) averaged over questions

Hidden test set — no public leaderboard shake-up prevention is typical for such tasks.

## Prizes

(Not explicitly listed in available public snippets — many recent Kaggle LLM/agentic competitions offer modest or no cash prizes, focusing on learning/ranking.)

Check the official [Overview → Prizes] section for up-to-date information.

## Data

Available in the [Data tab](https://www.kaggle.com/competitions/llm-agentic-legal-information-retrieval/data)

Typical structure for this kind of competition:

- Swiss federal laws (likely in structured / semi-structured format — articles, paragraphs, titles)
- Training / public dev set of **question → gold citations** pairs
- Possibly scraped / cleaned Swiss legislation corpus (SR / AS references)

File highlights usually include:

- `corpus.jsonl` / `laws.parquet` — full Swiss legal corpus
- `train.jsonl` — labeled question + correct article references
- `test.csv` / `sample_submission.csv` — public test questions (or format example)

## Submission Format

Most likely JSON or JSONL format containing:

```json
{
  "question_id": "q_123",
  "citations": [
    "SR 101 Art. 5 para. 2",
    "SR 311 Art. 12",
    ...
  ],
  "reasoning": "... optional chain-of-thought trace ..."
}