---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Goal

I focused on two cases that were easy to miss. The system could cite the right document but the wrong clause, or give an answer when the documents offered too little evidence.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Tested direct lookups, scenario questions and queries outside the collection. | 11/16/2026 | 11/16/2026 | LegalAI Staging Environment |
| 3 | Checked the document title, article number and quoted text against the original. | 11/17/2026 | 11/17/2026 | Vietnamese Legal Corpus |
| 4 | Worked with the team to record positive and negative ratings and written comments. | 11/18/2026 | 11/19/2026 | GitHub Repository |
| 5 | Updated the dashboard to show query volume, satisfaction ratings and the most frequently consulted documents. | 11/20/2026 | 11/20/2026 | GitHub Repository |
| 6 | Handled Bedrock timeouts, request rate limits and searches that returned no relevant passages. | 11/21/2026 | 11/22/2026 | AWS CloudWatch / System Logs |

### Results

In tests where the search found no supporting text, the app told the user it lacked enough information to answer. We could also use ratings and comments to decide which answers needed closer review.
