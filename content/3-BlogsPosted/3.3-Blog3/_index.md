---
title: "Blog 3"
date: 2026-11-12
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# BUILDING A RAG SYSTEM WITH AMAZON TITAN EMBEDDINGS V2 AND AMAZON NOVA LITE ON AWS

When building a chatbot to assist with legal document lookups, one core challenge our team encountered was ensuring the AI model answers strictly based on provided documents while offering verifiable citations.

For instance, when users ask questions in Vietnamese, their phrasing often differs from formal statutory terminology. Traditional keyword-based search can easily miss relevant legal clauses. To address this, our team adopted **Retrieval-Augmented Generation (RAG)**, combining semantic document retrieval with the language generation capabilities of a Large Language Model (LLM).

Based on the architecture diagram below, the system is divided into two main pipelines.

### 1. Data Ingestion Pipeline – Loading and Processing Documents

Before the chatbot can answer questions, source documents must be processed and stored in a format optimized for semantic search through 4 steps:

* **Step 1**: Source documents such as PDF, DOCX, and policy files are uploaded to **Amazon S3**.
* **Step 2**: **AWS Lambda** processes the content, splits documents into smaller segments (*Chunking*), and attaches Metadata such as document title, document number, clause, or source reference.
* **Step 3**: **Amazon Titan Text Embeddings V2** on Amazon Bedrock converts each text chunk into a `512`-dimensional vector.
* **Step 4**: The resulting vectors are stored in the **Qdrant** vector database alongside their corresponding text content and Metadata.

Splitting documents into smaller chunks allows the system to retrieve only the passages directly relevant to a question, avoiding the need to pass entire legal files into the AI model on every query.

### 2. Query & Generation Pipeline – Retrieving Context and Generating Answers

Once the corpus is indexed and stored, the system handles incoming user questions across 5 steps:

* **Step 5**: The user submits a Vietnamese question to the Backend API built with **FastAPI** and deployed on **AWS Lambda**.
* **Step 6**: **Amazon Titan Text Embeddings V2** encodes the question into a `512`-dimensional vector, matching the ingestion stage.
* **Step 7**: The system queries **Qdrant** by combining **Metadata Filtering** and **Cosine Similarity** to select the passages closest in meaning to the question.
* **Step 8**: The backend combines the question with the highest-similarity passages (*Top-K Context*) and sends them to **Amazon Nova Lite** via the **Converse API** on Amazon Bedrock.
* **Step 9**: The system returns the generated answer to the user along with citations to the original source documents.

### 3. Roles of Amazon Titan Embeddings V2 and Amazon Nova Lite

In this architecture, our team uses two separate models on Amazon Bedrock for distinct responsibilities:

* **Amazon Titan Text Embeddings V2** converts text into dense vectors for semantic search. It supports `256`, `512`, and `1024` vector dimensions; our project selects `512` dimensions to balance storage footprint and retrieval quality.
* **Amazon Nova Lite** reads the retrieved document passages and synthesizes the final response. Our team configures `Temperature` at `0.1` to reduce randomness in how the model phrases its answers.

### 4. Key Considerations When Building a RAG System

Answer quality depends heavily on data preparation and retrieval design. If chunks are cut too short, legal clauses can lose essential context; if chunks are too long, retrieval results may pull in irrelevant text.

For legal documents, storing accurate Metadata requires special attention. For example, when two documents address the same topic under different effective dates, proper filtering is necessary to avoid citing outdated rules. Additionally, when retrieved documents do not contain enough evidence to answer, the chatbot should inform the user instead of fabricating details.

Exploring this architecture showed that picking the AI model is only one piece of the puzzle—how documents are preprocessed, structured in Qdrant, and selected as context directly shapes the final output.

![RAG System on AWS with Amazon Titan Text Embeddings V2 and Amazon Nova Lite](Blog-3-RAG-Bedrock.png)

### Community Post Screenshot

![Facebook Group Post Screenshot](3.1.jpg)
![Facebook Group Post Screenshot](3.2.jpg)
![Facebook Group Post Screenshot](3.3.jpg)
### Link post 
* **FaceBook AWS Study group VN **:<https://www.facebook.com/groups/awsstudygroupfcj/posts/2368372810594344?locale=vi_VN>

### References

* **Amazon Bedrock**: <https://aws.amazon.com/bedrock/>
* **Amazon Titan Text Embeddings V2**: <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>
* **Amazon Nova Lite – Converse API**: <https://docs.aws.amazon.com/bedrock/latest/userguide/code-examples-converse.html>
* **Qdrant – Vector Search**: <https://qdrant.tech/documentation/search/search/>