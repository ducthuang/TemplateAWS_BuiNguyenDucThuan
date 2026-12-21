---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Goal

Some long questions brought back unrelated passages in the first prototype. I reviewed the search step and worked with the backend team to prepare for deployment on AWS.

### Work this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Reviewed response times and the passages retrieved for long questions, then revised the processing code. | 11/02/2026 | 11/02/2026 | GitHub Repository |
| 3 | Looked into model access and how to call Amazon Bedrock with `boto3`. | 11/03/2026 | 11/04/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 4 | Compared Amazon Titan and Amazon Nova models on cost, speed and support for Vietnamese. | 11/05/2026 | 11/05/2026 | AWS Bedrock Console |
| 5 | Helped set up the AWS environment and configure IAM permissions for Bedrock calls. | 11/06/2026 | 11/06/2026 | AWS IAM & Bedrock Docs |
| 6 | Configured the Qdrant Cloud cluster URL and API key, then measured query latency from the backend. | 11/07/2026 | 11/08/2026 | Qdrant Cloud Console |

### Results

The revised prototype responded faster, and the backend on AWS could query Qdrant Cloud. We chose Titan for embeddings and Nova for answer generation in the next round of work.
