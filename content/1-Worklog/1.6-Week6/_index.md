---
title: "Week 6 Worklog"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Research and optimize text segmentation (Chunking) strategies tailored for structured legal documents.
* Design a standardized Metadata schema to improve retrieval filtering accuracy and source citation transparency.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material              |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ------------------------------- |
| 2   | - Research text chunking methodologies: <br>&emsp; + Fixed-size Chunking <br>&emsp; + Recursive Character Splitting <br>&emsp; + Semantic / Structure-aware Chunking by Article/Clause <br>              | 10/05/2026 | 10/05/2026      | LangChain / LlamaIndex Docs     |
| 3   | - Experiment with `chunk_size` and `chunk_overlap` hyperparameters to ensure each text segment preserves complete legal context <br>                                                                    | 10/06/2026 | 10/06/2026      | Jupyter Notebook / Google Colab |
| 4   | - Design the Metadata schema for each chunk: <br>&emsp; + Document title, document number, and issuance date <br>&emsp; + Chapter, Article, Clause, and source file name <br>                           | 10/07/2026 | 10/07/2026      | System Design Documentation     |
| 5   | - Develop an automated Python module to parse document headings and attach structured metadata to every generated chunk <br>                                                                            | 10/08/2026 | 10/09/2026      | GitHub Repository               |
| 6   | - Package and validate the chunked dataset along with complete metadata, preparing it for the Vector Embedding pipeline <br>                                                                            | 10/10/2026 | 10/11/2026      | GitHub Repository               |


### Week 6 Achievements:

* Built an intelligent, structure-aware Chunker tailored to Vietnamese legal texts instead of naive mechanical splitting that breaks semantic continuity:
  * Preserved complete legal provisions within individual chunks
  * Eliminated mid-sentence or mid-clause truncation across articles

* Designed and implemented an automated metadata extraction module that tags every chunk with verifiable legal identifiers (Document Number, Chapter, Article, Clause).

* Packaged and validated the fully chunked and metadata-enriched dataset, ready for vectorization and ingestion into the Qdrant database.