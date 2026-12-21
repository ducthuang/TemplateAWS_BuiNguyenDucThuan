---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Goal

Changing the embedding model meant processing the document collection again so I could compare each passage with a question. I then checked the Vietnamese answers against the source text.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Used Amazon Titan Text Embeddings V2 for both documents and queries and rebuilt the index in Qdrant Cloud. | 11/09/2026 | 11/10/2026 | AWS Bedrock Documentation |
| 3 | Connected Amazon Nova Lite and varied `temperature`, `top_p` and `max_tokens` to adjust the wording and length of answers. | 11/11/2026 | 11/11/2026 | AWS Bedrock Documentation |
| 4 | Combined metadata filters with a similarity threshold to exclude less relevant passages. | 11/12/2026 | 11/13/2026 | Qdrant Documentation |
| 5 | Read the retrieved passages and compared Nova Lite’s answers with the originals. | 11/14/2026 | 11/14/2026 | Internal Test Suite |
| 6 | Adjusted asynchronous calls to Bedrock to reduce waiting time. | 11/15/2026 | 11/15/2026 | GitHub Repository |

### Results

On the test questions, the selected passages were more relevant and the Vietnamese answers were shorter. Asynchronous Bedrock calls also reduced the wait in the web app.
