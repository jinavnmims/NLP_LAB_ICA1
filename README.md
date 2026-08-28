# NLP Lab ICA — Crisis Intelligence

This repository contains the **NLP Lab Internal Continuous Assessment (ICA)** notebooks based on real-world crisis/disaster text data.

The assessment is designed around a simple idea:

> **Use NLP to turn a large collection of crisis messages into something useful for an emergency-response team.**

Both cases use concepts covered in **NLP Practicals 1–4**:

* Text preprocessing
* Bag of Words and TF-IDF
* N-grams
* Word embeddings
* Cosine similarity
* Classical machine-learning classification
* Precision, recall and F1-score
* Confusion matrices
* Error analysis

The assessment focuses on **NLP thinking and interpretation**, rather than syntax or implementation from memory.

---

## 📂 ICA Cases

There are two versions of the ICA. Students may be assigned one of the following cases.

### Case A — Crisis Classification

**Objective:** Build an NLP system that automatically categorizes incoming crisis messages into operational categories.

The task follows an end-to-end workflow:

```text
Raw Crisis Messages
        ↓
Preprocessing
        ↓
Text Representation
        ↓
Classification
        ↓
Evaluation
        ↓
Error Analysis
        ↓
Operational Model Audit
```

Students are asked to go beyond simply reporting accuracy.

The assessment explores questions such as:

* How well does the classifier perform?
* Which categories are difficult to distinguish?
* Why does the model make particular mistakes?
* Is overall accuracy sufficient?
* What happens when a new operational batch arrives?
* Which metric matters most when different errors have different consequences?
* Should the model be trusted without human review?

### Case B — Crisis Search Engine

**Objective:** Build a lightweight search engine over crisis-related messages.

Students experiment with:

```text
Query
  ↓
Text Representation
  ↓
Similarity / Ranking
  ↓
Relevant Crisis Messages
```

The case allows students to explore both:

* **TF-IDF-based retrieval**
* **Embedding-based retrieval**

The interesting part is not simply getting a search engine to return results, but understanding **why particular queries succeed or fail**.

Students investigate issues such as:

* vocabulary mismatch
* query formulation
* lexical vs semantic similarity
* irrelevant high-scoring results
* limitations of simple embeddings
* whether retrieving evidence is the same as answering a question

---

## 📓 Files

The student package contains two notebooks:

```text
CaseA_Classification/
    CaseA_CrisisIntelligence_Student.ipynb

CaseB_Search/
    CaseA_Search_ICA.ipynb
```

Each notebook contains the complete problem statement, dataset instructions, tasks and coding environment required for the assessment.

---

## 🧠 What is being assessed?

The ICA is **not primarily a coding test**.

Students are expected to demonstrate that they can:

1. Understand an NLP problem.
2. Make sensible preprocessing decisions.
3. Select an appropriate text representation.
4. Build an end-to-end NLP pipeline.
5. Evaluate the result using appropriate metrics.
6. Inspect and explain model/search failures.
7. Connect NLP results to the original real-world problem.
8. Make evidence-based decisions rather than blindly trusting a single metric.

A working program with no interpretation is therefore not sufficient for a strong submission.
