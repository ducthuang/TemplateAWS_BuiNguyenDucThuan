---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Integrate **Amazon Bedrock** into the production RAG pipeline using **Amazon Titan Text Embeddings V2** and **Amazon Nova Lite**.
* Improve document retrieval strategies to maximize context relevance and response precision.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material              |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ------------------------------- |
| 2   | - Integrate **Amazon Titan Text Embeddings V2** via Bedrock API to generate dense vector embeddings for legal documents and user queries <br> - Re-index the entire legal corpus onto Qdrant Cloud under the new vector space <br> | 11/09/2026 | 11/10/2026      | AWS Bedrock Documentation       |
| 3   | - Integrate **Amazon Nova Lite** as the primary LLM for response generation <br> - Fine-tune inference hyperparameters (`temperature`, `top_p`, `max_tokens`) for concise, legally accurate answers <br> | 11/11/2026 | 11/11/2026      | AWS Bedrock Documentation       |
| 4   | - Enhance document retrieval algorithms by combining Metadata Filtering with tuned Cosine Similarity score thresholds <br>                                                                              | 11/12/2026 | 11/13/2026      | Qdrant Documentation            |
| 5   | - Evaluate the relevance of retrieved document chunks (Context Relevance) and cross-check generated answers from Nova Lite against source texts <br>                                                     | 11/14/2026 | 11/14/2026      | Internal Test Suite             |
| 6   | - Optimize asynchronous API execution (`async`) when invoking Amazon Bedrock to minimize response latency on the web interface <br>                                                                     | 11/15/2026 | 11/15/2026      | GitHub Repository               |


### Week 9 Achievements:

* Successfully migrated the core AI engine to **Amazon Bedrock**, leveraging **Titan Text Embeddings V2** for vectorization and **Amazon Nova Lite** for response generation.

* Significantly improved retrieval precision and Vietnamese response quality through:
  * Metadata filtering combined with similarity score thresholding
  * Strict inference parameter tuning to eliminate off-topic or ungrounded elaborations

* Reduced end-to-end query latency by implementing asynchronous Bedrock API calls.