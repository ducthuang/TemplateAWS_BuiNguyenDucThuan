---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Build a document assistant on AWS from scratch

Start with an empty directory and three fictional policies. By the end, you will have a website where users sign in by email, ask a question and open the original passage below the answer. You will write the ingestion code, API and interface using an architecture inspired by LegalAI.

> **Question** I requested a shift swap 26 hours in advance. Has my schedule changed?
>
> **Expected answer** You met the deadline. The schedule changes only after the shift supervisor confirms.
>
> **Source to look for** Staff handbook, section 1 on shift swaps.

## What you will build

- [5.1 · Design the architecture]({{< relref "/5-Workshop/5.1-Workshop-overview" >}})
- [5.2 · Create an empty project]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
- [5.3 · Build the knowledge base and answer engine]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
- [5.4 · Publish the assistant]({{< relref "/5-Workshop/5.4-Deployment" >}})
- [5.5 · Test and troubleshoot]({{< relref "/5-Workshop/5.5-Validation" >}})
- [5.6 · Clean up resources]({{< relref "/5-Workshop/5.6-Cleanup" >}})

Each page names the files to create. Follow them in order to see how the output of one step feeds the next. Download the complete example below if you want to compare your work. It contains no credentials or preconfigured accounts.

<a href="./policy-assistant.zip" download>Download the complete example (ZIP)</a>

## Scope and cost

You can split the documents locally with Python. Starting in section 5.3.2, you need service accounts and may incur charges for model calls, storage and deployment. Use a separate environment, set a budget alert and follow section 5.6 when you finish.

All authorized accounts share one handbook. Each question stands alone and the assistant cites a single passage. Use fictional data until you implement document permissions and evaluate answer quality.
