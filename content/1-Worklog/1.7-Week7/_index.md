---
title: "Week 7 Worklog"
date: 2026-10-19
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Goal

I wanted to see whether the system could find a relevant clause when the question used different wording from the document.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Created a Qdrant collection, set its vector dimensions and selected cosine similarity. | 10/19/2026 | 10/19/2026 | Qdrant Documentation |
| 3 | Generated a vector for each passage and stored it in Qdrant with the text and source details. | 10/20/2026 | 10/21/2026 | GitHub Repository |
| 4 | Converted each question to a vector and retrieved the top K passages by similarity score. | 10/22/2026 | 10/22/2026 | Qdrant Python Client Docs |
| 5 | Wrote a prompt asking the model to base its answer only on the retrieved passages. | 10/23/2026 | 10/24/2026 | Prompt Engineering Guide |
| 6 | Ran the full workflow with our internal test questions. | 10/25/2026 | 10/25/2026 | GitHub Repository |

### Results

The first prototype answered several test questions using the relevant rules. I could inspect both the passage Qdrant returned and the model’s answer to check each step separately.
