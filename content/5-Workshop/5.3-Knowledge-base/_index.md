---
title: "Build the knowledge base and answer engine"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/5-workshop/5.3-s3-vpc/"]
---

## From a text file to search results

<img src="./ingest-en.svg" alt="Split the handbook, embed with Titan, store in Qdrant and test retrieval.">

Start with three short policies about shift swaps, leave and lost badges. Write a question for each section before running the program. This establishes what the search should find before you assess the quality of the generated answer.

| Test question | Evidence to find |
|---|---|
| Who confirms a shift swap? | Section 1, the shift supervisor |
| Where do I submit a leave request? | Section 2, the staff portal |
| Who should I tell if I lose my badge? | Section 3, Security |

## Two practical steps

- [5.3.1 · Write and split the handbook]({{< relref "/5-Workshop/5.3-Knowledge-base/5.3.1-Documents" >}})
- [5.3.2 · Index passages and generate answers]({{< relref "/5-Workshop/5.3-Knowledge-base/5.3.2-Vector-index" >}})

After the first step you can inspect three passages in Python. After the second, you can ask questions in Vietnamese or English from the terminal. Each passage contains both languages so you can compare equivalent questions.
