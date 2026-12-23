---
id: google-calliope-embedding-free-topic-discovery-shopping
title: "Embedding-free topic discovery in Google Shopping"
source: "Google Research — Knop & Lotfi"
url: "https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/"
published: "2026-12-22"
added: "2026-12-23"
category: llm-genai
tags: [topic-modeling, differential-privacy, query-understanding, taxonomy, llm-classification, google-shopping, merchant-analytics, clustering, distillation, smape]
novelty: 3
sourced_via: "full-text fetch"
---

# Embedding-free topic discovery in Google Shopping

**Source:** [Google Research — Knop & Lotfi](https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/) · Published 2026-12-22 · Added 2026-12-23
**Category:** LLMs & Generative AI · **Tags:** `topic-modeling`, `differential-privacy`, `query-understanding`, `taxonomy`, `llm-classification`, `google-shopping`, `merchant-analytics`, `clustering`, `distillation`, `smape`

## TL;DR

Google Shopping wanted to tell merchants why people search, not just what they type, without exposing anyone's queries. Its system, named Calliope in the research paper, skips embeddings and clustering. An LLM turns each query into keywords, a differentially private step keeps only common keywords, an LLM proposes a topic tree from them, and queries are then sorted into the tree. In production, lightweight distilled classifiers do the sorting over hundreds of millions of queries. The blog post gives no production accuracy figures. In the paper's public-dataset tests, the method was much better than the private clustering baseline at producing descriptions that match their clusters and about equal on cluster separation, but it cost roughly four times as much to run on the largest dataset.

## 1. Business context

- **The need.** Merchants want to know the situation behind a search, such as "preparing for a marathon" or "furnishing a small apartment", to plan catalogs and demand.
- **The old approach.** Reports showed raw query strings only when enough people had typed them (k-anonymity thresholds). Longer, more conversational queries rarely repeat word for word, so a large fraction of search volume was filtered out. Keyword reports also failed to group related queries.
- **Why not cluster embeddings?** Google names three problems: detail is lost when text becomes a single vector and labels must be reconstructed, fixed embeddings handle new trends badly, and adding privacy noise to cluster centres degrades them sharply.
- **The product.** The system powers "AI insights" in Google Merchant Center, across more than a hundred product categories.

## 2. Technical details

*Details marked "paper" come from the linked research paper, [CALLIOPE](https://arxiv.org/abs/2610.28797); the rest is from the blog post.*

**Three steps, applied recursively to build a tree**

1. **Abstraction.** An LLM reduces each query or document to key words, product requirements or situational cues.
2. **Synthesis.** An LLM reads the aggregated keywords and proposes a set of topics.
3. **Assignment.** Each item is classified into a topic, or into an "Uncovered" bucket.

**Where privacy enters.** Only the synthesis input is privatized. Keyword counts get random noise, and only keywords whose noisy count clears a threshold survive. The topic tree is built only from those keywords, so it inherits the guarantee at no extra privacy cost ("post-processing"). With stricter privacy fewer keywords survive and the tree becomes coarser rather than incoherent.

The two sources describe different noise: discrete Gaussian in the blog post, truncated discrete Laplace in the paper. The paper's guarantee covers a single document, and it names person-level privacy as future work. It also says that document assignments cannot be released and that cluster sizes need added noise. The blog post does not state the privacy budget or the unit protected in production.

**Production choices**
- Prompts ask for the "why" over the "what": "Dressing for a Wedding", not "Sneakers". Sibling topics must be phrased in parallel, and "Unknown" and "Other" buckets are mandatory.
- An automated LLM auditor removes topics that break brand-safety or policy rules.
- Running an LLM on every query is infeasible at this volume, so distilled classifiers label the full set.
- Quality is measured on *aggregated topic shares* using SMAPE, because merchants see trends and not individual labels.

**Paper evaluation.** Six public datasets, Gemini 3.5 Flash, privacy budgets ε of 0.1, 1 and 10, ten runs per setting. The baselines are the authors' own implementations of Clio (not differentially private) and Urania (private clustering).

## 3. Impact — potential & realized

**Realized in production.** The feature is live, and the taxonomy covers hundreds of millions of queries. The post reports **no** accuracy, coverage or merchant-outcome numbers.

**Realized in the paper**
- **Descriptions match their clusters better.** Asked to pick the right cluster for a set of conversations, an LLM judge did much better with Calliope's descriptions than with Urania's.
- **Cluster separation is on par.** On spotting the odd one out, the two perform about the same in the private settings.
- **Agreement with known labels** (normalized mutual information and adjusted Rand index) favours Calliope.
- **Strict privacy.** Urania's quality degrades rapidly at small ε, where it cannot produce a reasonable number of clusters.
- **Cost.** On MASSIVE, a dataset of about 1M utterances, a run cost about $175 against about $40 for Urania.

These comparisons are given mainly in figures, so exact scores are not quoted here.

**Potential.** The same recipe suits any team that must summarize sensitive free text, such as support tickets, survey answers or chatbot logs, and publish only group-level findings.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a practical recipe for private text analytics, with the production evidence left out

**What is new.** LLM-built topic trees already exist (TopicGPT is credited in the post). The contribution is where the privacy step sits. Privatizing a keyword histogram is far simpler than privatizing cluster centres, and everything built from it is covered.

**Two sentences I would not repeat to a privacy team without checking**
- *Assignment costs "zero additional privacy budget".* That holds for building the tree. The counts per topic that merchants see are computed from real queries, and the paper says such sizes need their own noise. The post does not describe that step.
- *"Provable" guarantees.* These depend on ε and on whether the unit is a query or a person. One shopper can issue many queries. Neither number is given.

**The evaluation choice is good and incomplete.** Scoring aggregate shares fits the product. But SMAPE needs a reference, and if that reference is the LLM's own labels, it measures how well the small model copies the large one, not whether the topics are right. The post does not say which.

**For data scientists.** The pattern is worth stealing even without privacy needs: LLM proposes the schema, a cheap classifier applies it, and you audit the aggregate. Hold the taxonomy fixed between periods. If it is rebuilt each time, a "trend" may just be a relabelling.

### Similar / related work

- [**Estimating Product-Specific Information in Online Reviews: Inference and Application to Digital Games**](2026-12-09-arxiv-product-specific-information-online-reviews.md) (in this bank) — turns free text into a measured quantity with proper uncertainty, which this post lacks
- [**CALLIOPE: Private Insights into AI Use, without Embeddings**](https://arxiv.org/abs/2610.28797) — the research paper behind the system
- [**Urania**](https://arxiv.org/abs/2506.04681) — the earlier differentially private approach that clusters embeddings; the paper's main baseline
- [**Clio**](https://arxiv.org/abs/2412.13678) — Anthropic's system for summarizing AI-assistant use, with heuristic privacy safeguards; also a baseline
- [**TopicGPT**](https://arxiv.org/abs/2311.01449) — prompt-based topic modelling that the post cites as inspiration

### Jargon buster

- **Embedding** — A list of numbers representing a text, so that similar texts sit close together.
- **Differential privacy (DP)** — A mathematical guarantee that the output barely changes if one record is added or removed.
- **ε (privacy budget)** — How much that output may change. Smaller means stricter privacy and more noise.
- **Post-processing** — The DP rule that anything computed only from a private output is also private.
- **k-anonymity threshold** — Showing a value only when at least k people share it.
- **Distilled classifier** — A small, cheap model trained to imitate a large one.
- **SMAPE** — Symmetric mean absolute percentage error, a scale-free measure of forecast or estimate error.
