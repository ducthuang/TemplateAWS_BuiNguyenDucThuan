---
title: "Proposal"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LegalAI – Looking up Vietnamese laws and HR policies

### 1. Project idea

When an employee asks “Where do I submit a leave request?”, a useful answer tells them where to send the form and points them to the relevant policy. That is what our team set out to build with **LegalAI** during the **AWS First Cloud AI Journey** internship.

Users ask questions in Vietnamese. LegalAI finds relevant passages and uses them to draft an answer. This approach is called **retrieval-augmented generation (RAG)**.

### 2. Why build LegalAI?

Legal texts and internal policies often sit in separate PDF, Word and TXT files. Someone looking for “time off” may miss a section called “annual leave” if they search only for those exact words.

We propose searching by meaning. Below the answer, readers can check the document title, chapter, article and clause. If the available text does not support an answer, the app will say so and suggest contacting HR or the legal team.

### 3. System architecture

![LegalAI system architecture](sodokientruclegalai.png)

#### From opening the website to receiving an answer

1. The user visits `legalai.id.vn`. **Amazon Route 53** manages the domain. **AWS Amplify Hosting** deploys the website and **Amazon CloudFront** delivers it over HTTPS.
2. The user signs in with a one-time passcode (OTP) sent by email. **Supabase PostgreSQL** stores account details, conversations and feedback.
3. **Amazon API Gateway** receives the question through a REST API and passes it to **AWS Lambda**. Lambda calls **Titan Text Embeddings V2** on **Amazon Bedrock** to turn the question into a vector.
4. **Qdrant Cloud** compares the question vector with the document vectors using cosine similarity. It returns the closest passages and their source details.
5. Lambda sends the question and selected passages to **Amazon Nova Lite** on Bedrock. The website displays the answer alongside the sources so readers can check the wording.

We use **AWS IAM** to give Lambda only the permissions it needs for each task. When the app slows down or a request fails, we review logs and response times in **Amazon CloudWatch**.

### 4. Implementation

#### Preparing the documents

We use Python with `PyMuPDF` and `python-docx` to read PDF and Word documents. We convert these documents and the TXT files to Markdown. The script removes repeated headers, splits the text by article and clause, and keeps the source details with each passage.

We call Titan through `boto3` to create vectors and write them to Qdrant Cloud using `qdrant-client`. When a policy changes, we can update the affected passages and rebuild the index.

#### Connecting the application

The Lambda function runs Python. We adjust memory and timeouts based on how long Bedrock calls take, then configure CORS and request limits in API Gateway. Amplify deploys the website automatically when the team updates the source code.

Users can rate each answer and leave a comment. The dashboard shows query volume, satisfaction ratings and the most frequently consulted documents. This helps us decide which answers to review.

### 5. Twelve-week plan

| Period | Main tasks | Expected result |
|---|---|---|
| Weeks 1–4 | Practice with VPC, IAM, EC2 and S3. Identify search needs and compare models that support Vietnamese. | System diagram and sample documents |
| Weeks 5–7 | Clean the documents, split them by provision and index them in Qdrant. | A prototype that retrieves sources and answers questions |
| Weeks 8–10 | Connect Bedrock, Lambda, API Gateway, Amplify and Supabase. Check citations and test the feedback flow. | A web app with sign-in, question answering and ratings |
| Weeks 11–12 | Test concurrent requests, review permissions and prepare the demo. | Source code, operating instructions and handover documents |

### 6. Estimated costs

For about **10,000 questions per month**, we estimate that the prototype will cost **$2.54–$3.54 per month**, or **$30.48–$42.48 per year** at the same level of use.

| Service | Estimated monthly cost (USD) | Assumption |
|---|---:|---|
| AWS Amplify Hosting and CloudFront | 0.50 | Builds, hosting and data transfer |
| Amazon Route 53 | 0.50 | One hosted zone |
| Amazon API Gateway | 0.04 | About 10,000 REST API requests |
| AWS Lambda | 0.00 | Requests and compute time stay within the free allowance |
| Amazon Bedrock | 1.50–2.50 | Volume of text processed by Titan and Nova Lite |
| Amazon CloudWatch | 0.00 | Logs and metrics stay within the free allowance |
| Qdrant Cloud and Supabase PostgreSQL | 0.00 | The prototype fits within the free plans |

Actual costs depend on query volume, the length of the passages sent to the model and each service’s remaining allowance. We can adjust our assumptions in the [AWS Pricing Calculator](https://calculator.aws/).

### 7. Risks and responses

| Risk | Likelihood | Impact | How we plan to respond |
|---|---|---|---|
| Incorrect answer or citation | Medium | High | Apply a similarity threshold, instruct Nova Lite to use only retrieved passages and show the source. Refer users to HR or the legal team when evidence is insufficient. |
| Slow responses from Bedrock or Qdrant | Low | Medium | Limit passage length, make asynchronous calls and set timeouts. If a retry fails, notify the user and check CloudWatch alerts. |
| Unexpected spending | Low | Medium | Set AWS Budgets alerts, cap response length with `max_tokens` and limit requests through API Gateway. If needed, temporarily suspend access through IAM. |

### 8. Expected outcomes

We will check whether users can find the right clause when they phrase a question in different ways. For questions outside the collection, the app should explain that it lacks enough information to answer. We will also measure response times when several people use the app at once.

If the approach works well, we can reuse the document processing steps for onboarding guides, IT support and internal finance policies.
