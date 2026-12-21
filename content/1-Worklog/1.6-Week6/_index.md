---
title: "Week 6 Worklog"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Goal

A fixed character limit can split one rule across two passages. I tested ways to keep each passage understandable on its own.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Compared fixed-length and recursive splitting with splitting at article and clause boundaries. | 10/05/2026 | 10/05/2026 | LangChain / LlamaIndex Docs |
| 3 | Varied `chunk_size` and `chunk_overlap` and checked the sentences at each boundary. | 10/06/2026 | 10/06/2026 | Jupyter Notebook / Google Colab |
| 4 | Chose the source fields for each passage, including the document title, number, issue date, chapter, article, clause and filename. | 10/07/2026 | 10/07/2026 | System Design Documentation |
| 5 | Wrote Python code to read headings and attach source details to each passage. | 10/08/2026 | 10/09/2026 | GitHub Repository |
| 6 | Checked the passages and their metadata before generating embeddings. | 10/10/2026 | 10/11/2026 | GitHub Repository |

### Results

I chose article and clause boundaries to reduce the number of sentences cut in two. We could trace a passage back to its place in the original file. The dataset was ready for indexing in Qdrant.
