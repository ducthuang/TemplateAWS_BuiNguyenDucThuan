---
title: "Event 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “AWS for Software & Technology Companies Day”

### Event Objectives

- Share practical strategies for bridging the gap from AI proof-of-concept (POC) to production deployment
- Introduce architectural foundations for building trusted, governed, and actionable data products for AI Agents
- Showcase Agentic AI tools for large-scale system migration and modernization on AWS

### Speakers

- **Hùng Gia** – Manager, Solutions Architecture, AWS (Opening Keynote)
- **Dũng Hà** – Solutions Architect, AWS (Session 1)
- **Bình Trần** – Senior Solutions Architect, AWS (Session 2)
- **Taiki Đặng** – Solutions Architect, Migration & Modernize | Security, AWS (Session 3)

### Key Highlights

#### Opening Keynote

- **Hùng Gia** opened the program and outlined AWS's direction for adopting AI reliably at enterprise scale.

#### Session 1: From Demo to Deployment – Solving Agentic AI's Toughest Challenges

- **Core Problem**: According to a 2025 S&P Global survey, organizations cancel an average of **46%** of AI POCs before production due to the *prototype-to-production chasm*.
- **Four Pillars for Production AI Agents**:
  - **Operational Excellence**: End-to-end Observability (*"you can't fix what you can't see"*), balancing cost, latency, and accuracy across Amazon Bedrock inference options.
  - **Data & Context**: Most agent failures stem from data rather than models. Invest in chunking strategies, relevance ranking, embedding quality, index freshness, and short/long-term memory via **AgentCore Memory**.
  - **Reliability**: Use deterministic code for calculations and rule checks instead of leaving everything to the agent; combine continuous testing via **AgentCore Evaluations** (13 built-in evaluators plus custom evaluators), A/B testing, and automatic rollback on quality drops.
  - **Trust**: Enforce identity verification, session isolation, pre-execution policies, and **Amazon Bedrock Guardrails** to block out-of-scope requests (e.g., refusing to disclose internal salary information).

#### Session 2: Building High-Quality Data Products for AI Agents

- **Core Message**: Humans pause when spotting suspicious figures using implicit reasoning, whereas AI Agents act immediately and *"fail confidently"* without clean data.
- **Five Properties of AI-Ready Data**: Trusted, Contextual, Traceable, Governed, and Operational.
- **Four Architectural Blocks (Built in Order)**:
  - **Data Contracts & Quality**: Catch bad data at the source using **Managed Service for Apache Flink**, **AWS Glue Data Quality**, and **Amazon SageMaker Catalog**.
  - **Traceability & Governance**: Record the full decision chain (requester, data version, lineage, tool calls) with **AgentCore Observability**, **AWS CloudTrail**, and **OpenLineage**. Enforce *Act-on-Behalf* permissions with **Cedar** policies and **AWS Lake Formation**.
  - **The Context Layer**: Standardize Business Glossary definitions, Metrics as code (`dbt`), entity relationships (Ontology / GraphRAG with **Amazon Neptune**), and Ground-truth SQL examples.
  - **From Searchable to Actionable**: Store open **Apache Iceberg** tables on **Amazon S3 Tables** so Athena, Redshift, and Spark share one copy of data; connect agents via open **MCP** and **A2A** protocols on **AgentCore Gateway**. Any write-back action requires 5 guardrails: narrow tools (typed inputs), hard Cedar limits, human approval for high-impact changes, idempotency keys, and full audit logging.

#### Session 3: Migration at Scale with Agentic AI: AWS Transform and Beyond

- **Paradigm Shift**: Moving from traditional migrations (speed tied to headcount) to **Agentic AI Migration**, where agents execute workflows and humans approve key decisions.
- **Integrated Tooling Ecosystem**:
  - **AWS Transform**: Purpose-built Agentic AI service for large-scale migration and modernization (over 7 billion lines of code processed, saving ~2 million manual hours). Covers free TCO assessment (*Assess*), wave planning (*Plan*), Landing Zone setup, network/firewall conversion to IaC (Terraform/CDK/CloudFormation), EC2 rehosting, and ECS/EKS containerization.
  - **Kiro (IDE / CLI)**: Conversational interface connected via MCP Server to monitor, control, and approve **AWS Transform** and **Cloud Migration Factory (CMF)** tasks directly inside the development environment.
  - **Amazon Bedrock AgentCore**: Orchestrates surrounding operational tasks for each migration wave (ServiceNow/Jira ticketing, post-cutover checks, email notifications).
- **Three Adoption Models**: **Assist** (keep existing CMF, add Kiro + AWS Transform Assessment), **Automate** (end-to-end AWS Transform automation with human-in-the-loop gates), and **Orchestrate** (unified AWS Transform + Kiro + AgentCore sharing context between humans and agents).

### Key Takeaways

- Moving AI from demo to production depends more on observability, evaluation loops, and data quality than swapping foundation models.
- Deterministic code and strict policy boundaries (**Cedar**, **Bedrock Guardrails**, least-privilege IAM) should handle rule enforcement and access control.
- Data platforms for AI must be built bottom-up: data contracts and lineage first, semantic context second, and guarded tool actions last.

### Applying to Work

- **Improve RAG Data & Context in LegalAI**: Refine article/clause chunking, metadata filtering (effective dates, document versions), and similarity thresholds so retrieved legal passages stay accurate and fresh.
- **Add Guardrails & Deterministic Checks**: Pair **Amazon Bedrock Guardrails** with deterministic validation for citation formatting and out-of-scope policy questions.
- **Strengthen Evaluation & Observability**: Build repeatable test sets and track latency, token usage, and retrieval errors in **Amazon CloudWatch** before deploying prompt or model updates.

### Event Experience

Attending **AWS for Software & Technology Companies Day** gave me a grounded perspective on what it takes to run AI systems beyond a working demo.

#### Learning from AWS Solutions Architects
- Sessions from **Hùng Gia**, **Dũng Hà**, **Bình Trần**, and **Taiki Đặng** connected architectural theory directly to real production bottlenecks such as the 46% POC cancellation rate.

#### Connecting Event Insights to LegalAI
- Seeing how chunking, relevance ranking, index freshness, and guardrails determine agent accuracy directly validated the issues our team encountered while building Vietnamese legal retrieval on Amazon Bedrock and Qdrant.

#### Event Photos

![Event Photo 1 - Check-in Tag](theten.jpg)

![Event Photo 2 - Check In with ACB’s Lead Tech](anhchekin.jpg)

![Event Photo 3 - Lab Work](anhlamlab.jpg)

> Overall, the event helped me look beyond calling LLM APIs and focus on data contracts, continuous evaluation, and guardrails when building reliable AI applications on AWS.