---
title: "Week 4 Worklog"
date: 2026-09-16
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Goal

A plausible answer can still cite the wrong clause. I looked at how to combine document search with a language model so readers could check the source.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Studied why large language models (LLMs) sometimes invent details or rely on outdated information. | 09/16/2026 | 09/16/2026 | LLM & RAG Research Papers |
| 3 | Mapped the two stages of retrieval-augmented generation (RAG). The first loads, splits and indexes documents. The second retrieves passages for the model to use in its answer. | 09/17/2026 | 09/17/2026 | LLM & RAG Research Papers |
| 4 | Examined how Vietnamese texts organize chapters, articles, clauses and points, and how to identify the version to cite. | 09/18/2026 | 09/18/2026 | Vietnamese Legal Corpus |
| 5 | Compared Qdrant, Chroma, FAISS and OpenSearch and proposed Qdrant for LegalAI. | 09/19/2026 | 09/19/2026 | Qdrant Documentation |
| 6 | Reviewed embedding models for Vietnamese and sorted the sample documents by file type. | 09/20/2026 | 09/22/2026 | HuggingFace / AWS Documentation |

### Results

We chose Python and Qdrant for the prototype. While preparing the samples, I saw why each passage needed its article and clause numbers. Those references let a reader find the original wording even when the model paraphrases it.
