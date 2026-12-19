---
title: "Proposal"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LegalAI: Enterprise Legal & HR Retrieval-Augmented Generation Platform
## A Serverless AWS Solution for Accurate Vietnamese Legal Information Retrieval

### 1. Executive Summary
**LegalAI** is an intelligent legal and internal human resources information retrieval platform developed during the AWS First Cloud AI Journey internship. Designed to eliminate time-consuming manual searches across dense Vietnamese regulatory and corporate policy documents, the platform combines a **Retrieval-Augmented Generation (RAG)** pipeline with a modern serverless web architecture. By leveraging **AWS Amplify**, **Amazon API Gateway**, **AWS Lambda**, and **Amazon Bedrock** (utilizing **Titan Text Embeddings V2** and **Amazon Nova Lite**) alongside **Qdrant Cloud** and **Supabase PostgreSQL**, LegalAI delivers fast, context-grounded answers with transparent source citations while maintaining low operational costs.

### 2. Problem Statement
#### What’s the Problem?
Employees, HR teams, and legal staff frequently spend hours manually searching through hundreds of pages of Vietnamese legal documents, labor codes, and internal company regulations (stored across disparate PDF, Word, and text files) to answer routine compliance or policy questions. Traditional keyword-based search lacks semantic understanding, while standalone Large Language Models (LLMs) suffer from hallucinations, outdated legal knowledge, and an inability to cite exact articles or clauses.

#### The Solution
LegalAI addresses these challenges through a structured RAG architecture hosted on AWS:
* **Frontend & Routing**: Built as a responsive web application hosted on **AWS Amplify** (backed by **Amazon CloudFront** CDN) and mapped to a custom domain via **Amazon Route 53**.
* **Authentication & Data Persistence**: Manages user sessions, conversation history, and administrative metadata using **Supabase PostgreSQL**, secured with **OTP Email** verification.
* **Serverless RAG Orchestration**: User chat requests pass through **Amazon API Gateway (REST API)** to **AWS Lambda**, which embeds the query via **Amazon Bedrock (Titan Text Embeddings V2)**, retrieves the top relevant legal chunks from **Qdrant Cloud Vector Database**, and synthesizes an accurate, cited answer using **Amazon Bedrock (Nova Lite)**.
* **Governance & Observability**: Secured with fine-grained **AWS IAM** execution permissions and monitored end-to-end with **Amazon CloudWatch**.

#### Benefits and Return on Investment
* **High Accuracy & Trust**: Grounds every response strictly in verified legal documents with explicit citations (Document Name, Chapter, Article, Clause), preventing AI hallucinations.
* **Operational Efficiency**: Reduces legal and HR policy lookup times from hours to seconds, freeing staff from repetitive manual inquiries.
* **Cost-Effective Serverless Scaling**: Pay-per-use pricing across Lambda, API Gateway, and Bedrock keeps monthly infrastructure costs minimal (under $3–$5/month for light-to-moderate internal usage) with zero idle server overhead.

### 3. Solution Architecture
The platform employs an event-driven, serverless AWS architecture integrated with managed vector and relational databases to separate web presentation, authentication, and AI retrieval workloads. The end-to-end request flow is illustrated below:

![LegalAI System Architecture](/images/2-Proposal/legalai_architecture.png)

#### AWS Services Used
* **Amazon Route 53**: Manages DNS routing for the custom application domain (`legalai.id.vn`).
* **AWS Amplify Hosting & Amazon CloudFront**: Builds, deploys, and delivers the frontend web application globally with low latency and SSL/TLS encryption.
* **Amazon API Gateway**: Exposes a secure REST API endpoint (`RAG REST API`) bridging the frontend application and the serverless AI backend.
* **AWS Lambda**: Orchestrates the core RAG workflow—processing user queries, calling embedding and generation models, querying Qdrant Cloud, and formatting cited responses.
* **Amazon Bedrock**: Provides serverless access to foundation models, specifically **Titan Text Embeddings V2** for semantic query/document vectorization and **Amazon Nova Lite** for fast, grounded Vietnamese answer generation.
* **AWS IAM**: Enforces the Principle of Least Privilege via dedicated Lambda execution roles to securely authorize calls to Bedrock and CloudWatch.
* **Amazon CloudWatch**: Captures execution logs, tracks API latency, and monitors system errors for troubleshooting.

#### External & Supporting Components
* **Qdrant Cloud Vector Database**: Stores dense vector embeddings and structured legal metadata payloads for high-speed Cosine Similarity search.
* **Supabase PostgreSQL**: Persists user profiles, conversation threads, chat history, and user feedback metadata.
* **OTP Email Service**: Handles passwordless one-time passcode verification during user registration and login.

### 4. Technical Implementation
#### Implementation Phases
The project follows four structured engineering phases across the 12-week internship:
1. **Requirements Analysis & Architecture Design (Weeks 2–4)**: Define legal retrieval requirements, benchmark Vietnamese embedding/LLM models, and design the AWS serverless + Qdrant architecture.
2. **Data Preprocessing & Vector Indexing (Weeks 5–7)**: Extract and clean raw PDF, DOCX, and TXT legal corpora into structured Markdown, apply structure-aware chunking by Article/Clause with rich metadata, and index vectors into Qdrant.
3. **Cloud Integration & RAG Optimization (Weeks 8–10)**: Migrate AI inference to **Amazon Bedrock** (Titan Embeddings V2 & Nova Lite), connect AWS Lambda with Qdrant Cloud and API Gateway, integrate Supabase PostgreSQL and Amplify hosting, and implement user feedback/admin analytics.
4. **Testing, Security Hardening & Handover (Weeks 11–12)**: Perform concurrency load testing, audit IAM permissions and API key security, finalize technical documentation, and deliver the live demo.

#### Technical Requirements
* **Data Pipeline**: Python (`PyMuPDF`, `python-docx`, `boto3`, `qdrant-client`) for automated text cleaning, metadata extraction, and vector upserts.
* **Cloud Backend**: Python-based AWS Lambda runtime configured with sufficient memory/timeout settings for Bedrock API calls, exposed via API Gateway with CORS and throttling controls.
* **Frontend & Database**: Modern web application deployed via AWS Amplify CI/CD, connected to Supabase PostgreSQL for state management and OTP email authentication.

### 5. Timeline & Milestones
* **Month 1 (Weeks 1–4)**: AWS core infrastructure onboarding (VPC, IAM, EC2, S3), LegalAI project kickoff, and LLM/RAG architectural research.
* **Month 2 (Weeks 5–8)**: Legal corpus cleaning and Markdown conversion, Article/Clause chunking with metadata, Qdrant vector database setup, and Amazon Bedrock integration design.
* **Month 3 (Weeks 9–12)**: Production deployment of Titan Embeddings V2 & Nova Lite, Amplify + Route 53 + API Gateway full-stack integration, response quality auditing, load testing, and final project presentation.

### 6. Budget Estimation
You can review the detailed cloud cost estimate on the [AWS Pricing Calculator](https://calculator.aws/) or download the [Budget Estimation File](../attachments/budget_estimation.pdf).

#### Estimated Monthly Infrastructure Costs (Light-to-Moderate Workload)
* **AWS Amplify Hosting & CloudFront**: ~$0.50/month (build minutes, static hosting, and data transfer).
* **Amazon Route 53**: $0.50/month (1 Hosted Zone).
* **Amazon API Gateway (REST API)**: ~$0.04/month (~10,000 requests).
* **AWS Lambda**: $0.00/month (covered within AWS Free Tier: 1M requests and 400,000 GB-seconds/month).
* **Amazon Bedrock (Titan Embeddings V2 & Nova Lite)**: ~$1.50 – $2.50/month (pay-per-token pricing based on ~10,000 queries and context tokens).
* **Amazon CloudWatch**: $0.00/month (covered within Free Tier for basic logs and metrics).
* **Qdrant Cloud & Supabase PostgreSQL**: $0.00/month (Free Tier clusters suitable for MVP and thesis scale).

**Estimated Total**: **~$2.54 – $3.54 USD/month** (~$30.48 – $42.48 USD/12 months).

### 7. Risk Assessment
#### Risk Matrix
* **LLM Hallucination or Inaccurate Legal Citations**: High impact, medium probability.
* **Third-Party Cloud Latency / API Timeouts (Bedrock or Qdrant Cloud)**: Medium impact, low probability.
* **Unexpected Token Spend / Cost Overruns**: Medium impact, low probability.

#### Mitigation Strategies
* **Hallucination Control**: Enforce strict system prompts instructing Nova Lite to answer *only* from retrieved context, apply Cosine Similarity score thresholds, and attach verifiable metadata citations to every chunk.
* **Latency & Availability**: Implement asynchronous API calls in Lambda, optimize chunk sizes to reduce input token counts, and configure proper timeout/retry logic with CloudWatch alarms.
* **Cost Governance**: Set up **AWS Budgets** alerts, restrict API Gateway rate limits/throttling, and cap `max_tokens` per response.

#### Contingency Plans
* Return a graceful fallback message advising users to consult HR/Legal personnel directly if Qdrant Cloud or Bedrock experiences transient downtime or returns zero matching documents above the confidence threshold.
* Use IAM policy restrictions and API Gateway throttling to immediately halt traffic spikes if anomalous usage is detected.

### 8. Expected Outcomes
#### Technical Improvements
* Replaces slow manual document searching with instant, semantic Vietnamese legal Q&A backed by verifiable source references.
* Delivers a fully serverless, zero-maintenance cloud architecture capable of scaling seamlessly as the organization adds new legal documents and users.

#### Long-Term Value
* Establishes a reusable, extensible enterprise RAG blueprint on AWS that can be expanded to additional internal knowledge domains (IT support, onboarding, financial policies) in future iterations.