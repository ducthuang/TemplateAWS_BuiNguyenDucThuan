---
title: "Blogs Posted"
date: 2026-11-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists and introduces the three technical blogs I posted to the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community during my internship, sharing practical lessons learned while building the **LegalAI** serverless Retrieval-Augmented Generation (RAG) platform:

### [Blog 1 - DEPLOYING A WEB INTERFACE FOR A RAG SYSTEM WITH AWS AMPLIFY HOSTING AND AMAZON ROUTE 53](3.1-Blog1/)
This blog walks through automating frontend CI/CD deployment using **AWS Amplify Hosting**, managing backend API endpoints via environment variables (`VITE_API_URL`), and configuring custom domains with free SSL/TLS certificates through **Amazon Route 53** and **Amazon CloudFront**[cite: 21, 22].

### [Blog 2 - GRANTING AWS LAMBDA PERMISSIONS TO INVOKE AMAZON BEDROCK: UNDERSTANDING LEAST PRIVILEGE THROUGH A RAG APPLICATION](3.2-Blog2/)
This blog explains how to secure serverless AI orchestration using **AWS IAM Execution Roles**, scoping permissions strictly to specific foundation model ARNs (**Titan Text Embeddings V2** and **Amazon Nova Lite**) under the Principle of Least Privilege while separating **CloudWatch Logs** permissions[cite: 23, 24].

### [Blog 3 - BUILDING A RAG SYSTEM WITH AMAZON TITAN EMBEDDINGS V2 AND AMAZON NOVA LITE ON AWS](3.3-Blog3/)
This blog details the end-to-end architecture of a Vietnamese legal RAG system divided into Data Ingestion and Query/Generation pipelines—leveraging **Amazon S3**, **AWS Lambda**, **Qdrant** vector search, **Amazon Titan Text Embeddings V2** (512-dimensional vectors), and **Amazon Nova Lite** via the Converse API[cite: 29, 30].