---
title: "Week 5 Worklog"
date: 2026-09-23
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Goal

Our source files came in several formats. I needed a common format that would preserve headings and keep the provisions in order.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Sorted legal documents and internal policies into PDF, Word and TXT files. | 09/23/2026 | 09/23/2026 | LegalAI Document Repository |
| 3 | Tried `PyMuPDF`, `pdfplumber` and `python-docx`. Checked Vietnamese diacritics, stray characters and repeated headers and footers. | 09/24/2026 | 09/24/2026 | Python Documentation |
| 4 | Wrote a script to convert the files to Markdown while preserving the heading levels. | 09/25/2026 | 09/25/2026 | GitHub Repository |
| 5 | Uploaded the originals and cleaned files to Amazon S3 so the team could track versions together. | 09/26/2026 | 09/26/2026 | AWS Management Console (S3) |
| 6 | Compared the converted provisions with the originals to spot omissions and errors. | 09/27/2026 | 09/29/2026 | LegalAI Document Repository |

### Results

The Markdown files kept the chapter, article and clause headings after I removed page numbers, watermarks and repeated headers. We could use those headings to split the text and refer back to the originals in S3.
