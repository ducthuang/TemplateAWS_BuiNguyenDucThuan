---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Review and optimize the core RAG pipeline performance, and research the **Amazon Bedrock** service.
* Coordinate with the Backend team to configure the AWS deployment environment and establish connectivity with **Qdrant Cloud**.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------- |
| 2   | - Evaluate limitations of the initial RAG pipeline (response latency, context noise on complex queries) and refactor core processing modules <br>                                                       | 11/02/2026 | 11/02/2026      | GitHub Repository                        |
| 3   | - Research **Amazon Bedrock**: <br>&emsp; + Serverless Foundation Models architecture <br>&emsp; + Enable Model Access and invoke APIs via AWS SDK (`boto3`) <br>                                       | 11/03/2026 | 11/04/2026      | <https://docs.aws.amazon.com/bedrock/>   |
| 4   | - Benchmark available foundation models on Amazon Bedrock suited to project cost and latency targets (Amazon Titan and Amazon Nova model families) <br>                                                 | 11/05/2026 | 11/05/2026      | AWS Bedrock Console                      |
| 5   | - Collaborate with Backend teammates to provision the AWS deployment environment and configure IAM Policies for secure Amazon Bedrock invocation <br>                                                   | 11/06/2026 | 11/06/2026      | AWS IAM & Bedrock Docs                   |
| 6   | - Configure production connectivity from the Backend service to **Qdrant Cloud** (manage API Keys, Cluster URL, and verify query latency) <br>                                                          | 11/07/2026 | 11/08/2026      | Qdrant Cloud Console                     |


### Week 8 Achievements:

* Refactored and streamlined the initial RAG processing code to reduce latency and improve maintainability before migrating to managed cloud AI services.

* Mastered the architecture and integration workflow of **Amazon Bedrock** using the AWS SDK (`boto3`):
  * Configured Model Access permissions and IAM Policies adhering to least-privilege security
  * Selected **Amazon Titan** and **Amazon Nova** models as the optimal balance of Vietnamese comprehension, speed, and cost

* Successfully established and verified network connectivity between the AWS-hosted Backend environment and **Qdrant Cloud**, preparing the infrastructure for full cloud AI integration[cite: 1, 2].