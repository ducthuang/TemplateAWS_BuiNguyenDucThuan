---
title: "Week 5 Worklog"
date: 2026-09-23
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Collect, classify, and standardize the legal and internal policy document repository from multiple file formats.
* Build an automated text extraction and Data Cleaning pipeline to prepare clean inputs for the RAG system.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material              |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ------------------------------- |
| 2   | - Aggregate and categorize legal documents and internal regulations across PDF, Word (.docx), and TXT formats <br>                                                                                      | 09/23/2026 | 09/23/2026      | LegalAI Document Repository     |
| 3   | - Research Python text extraction libraries (`PyMuPDF`, `pdfplumber`, `python-docx`) <br> - Resolve Vietnamese font encoding issues, special characters, and redundant headers/footers <br>             | 09/24/2026 | 09/24/2026      | Python Documentation            |
| 4   | - Develop automated scripts to convert raw documents into standardized Markdown format while preserving hierarchical section headings <br>                                                              | 09/25/2026 | 09/25/2026      | GitHub Repository               |
| 5   | - Upload both raw and cleaned datasets to Amazon S3 for centralized storage and version management across the team <br>                                                                                 | 09/26/2026 | 09/26/2026      | AWS Management Console (S3)     |
| 6   | - Perform cross-verification on extracted text quality to ensure no critical legal articles or clauses were lost or distorted <br>                                                                      | 09/27/2026 | 09/29/2026      | LegalAI Document Repository     |


### Week 5 Achievements:

* Built an automated document extraction and cleaning toolkit capable of converting PDF, Word, and TXT files into structured Markdown:
  * Preserved original document hierarchy (Chapters, Articles, Clauses)
  * Stripped out noise such as page numbers, watermarks, and repetitive headers/footers

* Standardized the Vietnamese legal corpus and synchronized both raw and processed datasets onto **Amazon S3** for shared team access.

* Verified data integrity across the entire cleaned dataset, ensuring high-quality input for the upcoming chunking and embedding stages.