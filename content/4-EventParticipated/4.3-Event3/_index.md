---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “AWS FCAJ & DurrowJones – The Software Factory”

### Event Overview

- **Event Name:** AWS FCAJ & DurrowJones – *The Software Factory: What Will Future Engineers Do When AI Writes Code for You?*
- **Co-organizers:** DurrowJones & AWS First Cloud AI Journey (FCAJ)
- **Date & Time:** Saturday, December 19, 2026 | 09:00 AM – 12:00 PM
- **Location:** 26th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ben Nghe Ward, District 1 (Saigon Ward), Ho Chi Minh City
- **Role:** Attendee

![Event 3 Check-in Photo - 26th Floor, Bitexco Financial Tower](anhcheckin.png)

---

### Event Objectives

- Decode the structural shift from traditional *AI-assisted coding* to *Agentic Development*, **The Software Factory**, and **Dark Factory** architectures.
- Clarify the evolving role of software and data engineers when AI agents generate, refactor, and test a growing share of production code.
- Equip technology students with a practical framework centered on **Systems Thinking**, **Engineering Judgement**, and **System Ownership**.
- Ground future-of-engineering discussions in real industry lessons from leading teams rather than short-lived hype.

---

### Speakers

#### Speaker 1: Anurag (Anu) – CEO, DurrowJones

- Shared strategic perspectives on how AI-native engineering organizations are redesigning software delivery pipelines to build smarter and scale faster without sacrificing reliability.

![Speaker 1 - Anurag (Anu), CEO of DurrowJones](anuspeaker.png)

#### Speaker 2: Nguyen Hoai Nhan – AI Engineering Lead, DurrowJones

- Delivered technical insights into orchestrating AI agents, verification loops, and quality gates inside modern software factories.

![Speaker 2 - Nguyen Hoai Nhan, AI Engineering Lead at DurrowJones](NguyenHoaiNhanSpeaker.png)

*(The event also featured a Special Guest Speaker joining the candid Q&A session.)*

---

### Key Highlights (In-Depth Analysis)

#### 1. Evolution Toward “The Software Factory”

A central theme of the event was that AI is no longer just an autocomplete plugin inside an IDE. Engineering teams are progressing through four distinct maturity stages:

| Stage | How Engineers Work | Role of AI | Primary Bottleneck |
| --- | --- | --- | --- |
| **AI-Assisted Coding** | Developers write code manually with inline suggestions. | Generates snippets, explains errors, drafts boilerplate. | Individual typing & review speed. |
| **Agentic Development** | Developers delegate scoped tasks and supervise multi-step execution. | Plans changes, edits multiple files, runs terminal commands and tests. | Context quality & specification clarity. |
| **The Software Factory** | Humans design workflows, policies, and verification pipelines. | Orchestrated agents execute implementation, testing, and PR preparation in parallel. | Automated verification & system governance. |
| **Dark Factory** | Humans focus primarily on product intent, architecture, and risk boundaries. | End-to-end delivery loops run with minimal manual intervention. | Trust, observability, and auditability. |

In a true **Software Factory**, AI agents, orchestration workflows, automated test suites, and human engineers operate together as one integrated production system. Speed comes from automation, while safety comes from structured verification gates.

#### 2. Three Core Competencies for Next-Generation Engineers

As AI agents reduce the manual cost of writing syntax, the engineering bar shifts upward toward three durable pillars:

- **Systems Thinking**
  - Understanding how components interact end-to-end: API contracts, data lineage, database schemas, caching, cloud networking, latency budgets, and failure propagation.
  - Recognizing that an AI-generated patch can pass a local unit test while still breaking downstream services or violating data consistency.
- **Engineering Judgement**
  - Evaluating architectural trade-offs (cost vs. latency vs. accuracy, serverless vs. containers, managed services vs. self-hosted infrastructure).
  - Spotting subtle edge cases, hallucinations, or insecure defaults in generated code before they reach production.
  - Knowing *what* should be delegated to AI agents and *what* must remain deterministic, strictly typed code.
- **System Ownership**
  - Taking full accountability for software outcomes in production—not merely shipping code that compiles.
  - Owning automated evaluation, monitoring, security boundaries, rollback strategies, and long-term maintainability.

#### 3. Practical Industry Lessons (Beyond the Hype)

Rather than relying on abstract predictions, the speakers compared real-world engineering practices from pioneering organizations including **Stripe**, **Shopify**, and **OpenAI**, alongside analytical insights from **Anthropic** and **The Pragmatic Engineer**. Key recurring patterns included:

- High-performing teams pair AI code generation with **strict automated guardrails** (type systems, linters, CI tests, and staged rollouts).
- Developer productivity gains disappear if code review becomes a rubber stamp; clear specs and concise diffs are essential to keep human reviewers effective.
- Investing in clean repositories, strong documentation, and observable infrastructure amplifies the value of AI agents far more than simply switching to a larger model.

---

### Applying to Work (Connection to LegalAI)

The principles discussed at *The Software Factory* map directly to our **LegalAI** RAG project on AWS:

- **Systems Thinking across the RAG Pipeline**: Treating LegalAI not as a single Bedrock prompt, but as an interconnected pipeline spanning document ingestion on **Amazon S3**, article/clause chunking in **AWS Lambda**, 512-dimensional vector indexing in **Qdrant Cloud**, retrieval filtering, and answer generation with **Amazon Nova Lite**.
- **Engineering Judgement in Model & Parameter Selection**: Balancing cost, speed, and Vietnamese retrieval precision by choosing **512-dimensional** Titan Text Embeddings V2 vectors and low `temperature` (`0.1`) instead of defaulting to larger, costlier configurations.
- **System Ownership through Verification**: Refusing to rely blindly on LLM fluency—enforcing metadata filtering by effective date/document version, keeping verifiable citations in every answer, and handling out-of-scope questions safely instead of fabricating legal advice.

---

### Event Experience & Personal Reflection

Attending **AWS FCAJ & DurrowJones – The Software Factory** at the AWS office on the 26th floor of Bitexco Financial Tower gave me a clear, realistic framework for preparing as a Data Science and Cloud Engineering student.

- The contrast between *AI-assisted coding* and a full *Software Factory* helped me see why strong fundamentals in architecture, testing, and cloud governance matter even more when AI tools are widely available.
- The open Q&A session and networking with peers reinforced that writing code is only one part of engineering; asking the right questions, evaluating trade-offs clearly, and owning final outcomes are what truly differentiate engineers in the AI era.

> Overall, the event reshaped how I view my future career: moving from simply writing code to designing reliable systems, exercising sound engineering judgement, and taking end-to-end ownership of AI-powered products.