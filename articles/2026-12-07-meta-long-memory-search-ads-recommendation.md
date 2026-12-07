---
id: meta-long-memory-search-ads-recommendation
title: "Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation"
source: "Meta Engineering"
url: "https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/"
published: "2026-12"
added: "2026-12-07"
category: personalization-recsys
tags: [ads-ranking, long-user-history, retrieval-augmented, mmr, diversity, vector-search, catastrophic-forgetting, replay-training, normalized-entropy, history-scaling, compute-efficiency, meta]
novelty: 4
sourced_via: "full-text fetch"
---

# Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation

**Source:** [Meta Engineering](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/) · Published 2026-12 · Added 2026-12-07
**Category:** Personalization & Recommender Systems · **Tags:** `ads-ranking`, `long-user-history`, `retrieval-augmented`, `mmr`, `diversity`, `vector-search`, `catastrophic-forgetting`, `replay-training`, `normalized-entropy`, `history-scaling`, `compute-efficiency`, `meta`

## TL;DR

Meta treats a user's long engagement history as a document corpus and each ad request as a query: a RAG-style retriever with Maximal Marginal Relevance (MMR) picks a small, relevant and diverse slice of history for the ranking model. The same retrieval also chooses older training examples to replay against forgetting. In production since 2025, Meta reports +1% CTR on Facebook Feed and Reels ads and +1.2% conversion rate. It also reports better offline NE than linear "LastN" history scaling at 5-10x better compute efficiency ("modeling ROI").

## 1. Business context

- **The limit.** Meta keeps scaling its ads models (sequence learning, then the GEM foundation model "trained at LLM scale"), but they are limited by how much user history they can use. Long-term signals such as seasonal shopping habits and evolving interests fall outside short windows.
- **Prior state: LastN.** The default keeps only the last N events or days. It is simple and filters noise, but it "discards relevant history and applies the same cutoff to every person."
- **Three challenges with going longer:**
  - *Relevance*: most of a full history does not help; the useful part must not be "diluted by everything else."
  - *Cost*: storing, serving and processing histories grows "linearly to quadratically" with length, which real-time ranking cannot afford.
  - *Catastrophic forgetting*: models trained on rolling windows of recent data gradually overwrite older patterns.
- **The bet.** Treat history scaling as a **retrieval problem**, not a longer-sequence problem. Advertiser value comes from matching ads to consideration cycles longer than a recent window.

## 2. Technical details

**RAG mapping (query → index → retrieval → augmentation).**
- **Query.** Each ad request builds a query from signals such as recency, user cohort, ad category and interest topics (Figure 1 also lists target ad and seasonal events). Figure 2 shows the query inputs as the user's realtime embedding, the current ad's embeddings and contextual features. A query can weight topical relevance ("history related to this ad category") or recency.
- **Index.** Eligible history is split into retrievable units across time and topic, like document chunks. Each unit summarises engagement from **one data source over a defined time period**. Figure 1 names five indexes: event, user embedding, seasonal pattern, cross-user and training data. Figure 2 shows "lifelong training rows" and a "lifelong user representation" (per-source embeddings) behind inverted indexing plus vector search.
- **Retrieval.** A retrieval model scores index entries against the query and turns "sparse, noisy event data into a compact set of relevant, non-redundant signals."
- **Augmentation.** Retrieved entries go to the ranking model as embeddings, training examples, or events for user sequence models and GEM.

**Relevance vs diversity: MMR.** The closest matches to a request tend to be near-copies of the same recent interest. They are relevant but add little information and crowd out the older signals that justified a longer history. Each candidate is therefore scored on (a) fit to the current decision, measured against both the user's current interests and the ad being ranked, minus (b) similarity to entries already selected. The goal is to cover a recent interest, a recurring one and a longer consideration cycle, rather than one interest repeated many times. (MMR is Carbonell & Goldstein, SIGIR 1998, linked in the post.)

**Serving inside the ranking latency budget.** The post names four separate levers:
- *Time-based chunking*: consecutive days grouped into **weekly** units, which shrinks what is stored and searched.
- *Compact representations*: learned representations quantized into compact numeric formats, cutting memory and bandwidth.
- *Nearest-neighbour search over a vector index*: no scan of a person's full history per request.
- *Asynchronous preparation*: indexing happens before the request, off the latency-critical path.

**Two applications on one pipeline.**
- **Application 1, long-memory representations (inference).** Retrieved historical embeddings are added as ranking features. Figure 3 shows "lifelong embeddings" and "realtime embeddings" combined through an affine and a quadratic embedding-interaction module. These are concatenated with sparse, sequence and dense embeddings before the over-arch. Previous paradigm: a fixed, recent behaviour embedding on every request. The request now carries "a small subset of embeddings, not months of raw embeddings."
- **Application 2, long-memory data (training).** Older labelled examples are retrieved and replayed in a **second training pass** to counter forgetting. Figure 4: first-pass training, then learning-rate and loss setup, then second-pass training on epoch-N rows plus augmented rows. Dense and over-arch parameters are transferred from the production model and sparse parameters are reset. Training "revisits targeted examples instead of reprocessing all available history."
- The post says the two reinforce each other: replayed data teaches *when* long-horizon signals matter, and online retrieval makes them available at request time. Shared infrastructure means gains in one carry over to the other.

## 3. Impact — potential & realized

**Measured (as reported; no experiment details given).**
- **Online:** "Deployed into production for major ads ranking models since 2025." The post reports a **+1% click-through rate** lift for ads on Facebook Feed and Reels, credited to "selective long-horizon learning," and, in its summary bullets, a **+1.2% conversion rate** lift. It does not say which application (embeddings, replay or both) drives each number. It also gives no test duration, traffic share, confidence intervals or advertiser-value metrics.
- **Offline (Figure 5, NE% vs history-scale multiplier; values read from the chart and approximate; lower is better):**
  - *CVR model:* LastN linear scaling reaches about −0.14% NE at 1x and then **plateaus at about −0.20% from 2x to 4x**. Memory Search reaches about −0.20% at 1x, −0.25% at 2x and **−0.28% at 4x**.
  - *CTR model:* LastN **flattens at about −0.10 to −0.11%** from below 1x through 4x. Memory Search reaches about −0.13% at 1x, −0.20% at 2x and **−0.25% at 4x**, still improving.
  - The data-science point: naive history scaling saturates early, while selective retrieval keeps turning extra history into NE gains.
- **Compute:** "5-10x more efficient on compute than linear history scaling" (summary). The body is more careful: "combined with system improvements, delivers **5-10x better modeling ROI** while adding minimal end-to-end serving overhead." The serving overhead is not quantified.

**Potential / future work (stated plans, not results).**
- Bring long history directly into user sequence models by condensing it into fixed-length sequences at both the raw-event and latent-representation levels.
- Further model-infrastructure co-design, longer histories, and capturing seasonal patterns that recur year over year.
- Framing for the field: "larger models and longer raw sequences aren't the only options." Selective long-history context is presented as another scaling axis.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A clean production reframing of history scaling as retrieval, with a useful scaling curve

Retrieving relevant parts of user history is not new: search-based user-interest modelling (SIM/ETA-style hard and soft search) has done it for years. What is new here is the full RAG framing at Meta scale. It uses multi-source, time-chunked "documents," puts MMR diversity in the retriever, and reuses the same index to choose **replay training data** against catastrophic forgetting, which is the less common and more interesting half. Figure 5 is the part a data scientist should take away: LastN NE gains flatten after about 1-2x history, while retrieval keeps improving through 4x. That is a concrete argument that the binding constraint is selection, not raw length.

The measurement story is thin for a DS reader. +1% CTR and +1.2% CVR come with no CIs, duration, holdout design or advertiser-side metrics. The CVR figure appears only in the summary. "5-10x" moves between "compute efficiency" and "modeling ROI combined with system improvements." Long-memory features are also exactly the kind whose value can change over time (novelty or seasonality effects), so long-running holdouts would matter more than usual. To copy this: start with the cheap version (weekly-chunked per-source embeddings, ANN retrieval keyed on the target item, MMR re-selection) and benchmark it against simply lengthening LastN on the same NE-vs-cost curve before building replay training.

### Similar / related work

- [**SequenceO1: End-to-End Ultra-Long (100K) Sequence Modeling in Recommendation with Low-Rank Caching**](2026-09-13-bytedance-sequenceo1-ultra-long-sequence-recsys.md) (in this bank) — ByteDance's opposite choice: compress the full 100K-event history into a sketch and keep it end to end, rather than retrieving a subset; it reports online Douyin lifts at a fraction of naive cost.
- [**The Window Lever: Longer Observation Windows Outweigh the Observed Effects of Data, Capacity, and Architecture in Customer Behavior Forecasting**](2026-11-20-amazon-window-lever-observation-windows-customer-forecasting.md) (in this bank) — Amazon's offline comparison across eight model families finds history-window length associated with much larger accuracy gains than data size or architecture. It is complementary evidence that history length is a first-class scaling lever.
- [**GEM Training: How Meta Doubled the Efficiency of Its LLM-Scale Ads Foundation Model**](2026-08-31-meta-gem-training-llm-scale-ads-efficiency.md) (in this bank) — the foundation model that Long Memory Search feeds retrieved events and embeddings into.

### Jargon buster

- **LastN** — keep only the most recent N events (or days) of a user's history as model input; simple, but it uses one cutoff for everyone.
- **Retrieval-augmented generation (RAG)** — fetch relevant documents for a query and add them to a model's context; here the "documents" are chunks of a user's engagement history.
- **Maximal Marginal Relevance (MMR)** — a greedy selection rule that rewards relevance to the query and penalises similarity to items already chosen, so the selected set is diverse.
- **Normalized Entropy (NE)** — Meta's offline metric for CTR/CVR models: log loss divided by the entropy of the background click rate; lower is better, and gains of a few tenths of a percent are significant at this scale.
- **Catastrophic forgetting** — when a model trained continually on recent data overwrites patterns learned from older data.
- **Replay (second-pass) training** — re-training on selected older examples alongside fresh data so the model keeps long-horizon patterns.
