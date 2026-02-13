# Credibility_Drift_Attacks
Credibility Drift Attacks

# Credibility Drift Attacks: LLM-Crafted Manipulations That Flip News Believability

This repository contains the code and resources for our WSDM 2026 paper on **credibility drift attacks** — a new class of adversarial manipulations where large language models (LLMs) generate **meaning-preserving rewrites** that systematically shift perceived news believability without introducing explicit false facts.

Unlike traditional misinformation attacks that change factual content, credibility drift attacks operate by modifying **credibility cues** such as tone, certainty, provenance signals, structure, and framing. These subtle transformations can flip human and model believability judgments while preserving topical relevance and lexical overlap.

---

## 🔍 Overview

We define **credibility cues** as measurable linguistic, structural, provenance, and pragmatic features that influence how readers interpret a news article.

**Credibility drift** refers to LLM-mediated changes that:
- preserve core meaning and topic
- maintain high lexical overlap
- modify rhetorical or provenance signals
- shift perceived believability and interpretation

This repository implements:
- Scenario-based credibility drift attacks
- Constrained LLM rewrite pipeline
- Proxy believability classifiers
- Attack Success Rate (ASR) evaluation
- Reproducible experimental setup

---

## 🎯 Key Contributions

- Credibility drift attack framework
- Scenario-conditioned rewrite generation
- Five credibility drift subtypes
- Ten attack transformation scenarios
- LLM-based constrained rewrite pipeline
- Proxy believability evaluation models
- Scenario-level Attack Success Rate (ASR) measurement

---

## 🧠 Credibility Drift Subtypes

Our attack scenarios are organized into five functional subtypes:

**Rhetorical drift**
- sensational tone
- neutral tone
- more certainty
- more hedging

**Provenance drift**
- high credibility specificity
- low credential source

**Structural / Syntactic drift**
- removing parentheticals
- passive voice conversion

**Content / Argumentation drift**
- adding counter evidence

**Social drift**
- viral framing
- hashtag amplification

---



