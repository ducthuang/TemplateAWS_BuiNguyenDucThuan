---
title: "Week 4 Worklog"
date: 2026-09-16
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Conduct in-depth research on Large Language Models (LLMs) and the Retrieval-Augmented Generation (RAG) architecture.
* Evaluate the feasibility of applying artificial intelligence to Vietnamese legal document retrieval.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material              |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ------------------------------- |
| 2   | - Study the operating principles of Large Language Models (LLMs) <br> - Investigate hallucination phenomena and knowledge limitations of standalone LLMs <br>                                           | 09/16/2026 | 09/16/2026      | LLM & RAG Research Papers       |
| 3   | - Research the Retrieval-Augmented Generation (RAG) architecture: <br>&emsp; + Indexing pipeline (Load, Split, Embed, Store) <br>&emsp; + Retrieval & Generation workflow <br>                          | 09/17/2026 | 09/17/2026      | LLM & RAG Research Papers       |
| 4   | - Analyze specific characteristics of Vietnamese legal documents (hierarchical structure: Chapter, Article, Clause, Point; strict citation accuracy and version updates) <br>                           | 09/18/2026 | 09/18/2026      | Vietnamese Legal Corpus         |
| 5   | - Compare Vector Database solutions (Qdrant, Chroma, FAISS, OpenSearch) <br> - Propose and select Qdrant as the vector storage engine for the **LegalAI** project <br>                                  | 09/19/2026 | 09/19/2026      | Qdrant Documentation            |
| 6   | - Benchmark Embedding models with strong Vietnamese language support <br> - Collect and organize sample legal datasets for initial prototyping <br>                                                     | 09/20/2026 | 09/22/2026      | HuggingFace / AWS Documentation |


### Week 4 Achievements:

* Gained a deep understanding of how RAG operates and why it effectively resolves the challenge of accurate legal source citation while minimizing hallucinations:
  * Clear separation between parametric model knowledge and external domain knowledge
  * Grounded response generation with verifiable references

* Finalized the core AI/RAG technology stack for the **LegalAI** project (Python, Qdrant Vector Database, Vietnamese-capable Embedding models, and LLMs).

* Collected and categorized an initial multi-format sample dataset of Vietnamese legal regulations to serve as input for the data preprocessing phase.