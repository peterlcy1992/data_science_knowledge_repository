---
id: arxiv-shopee-business-controllable-autoregressive-reranking
title: "Efficient Business-Controllable Autoregressive Re-ranking for Industrial Recommendation"
source: "Shopee (arXiv cs.IR)"
url: "https://arxiv.org/abs/2612.04447"
published: "2026-12"
added: "2026-12-04"
category: personalization-recsys
tags: [re-ranking, autoregressive, generative-recommendation, transformer, serving-latency, business-rules, a-b-testing, e-commerce, shopee]
novelty: 3
sourced_via: "full-text fetch"
---

# Efficient Business-Controllable Autoregressive Re-ranking for Industrial Recommendation

**Source:** [Shopee (arXiv cs.IR)](https://arxiv.org/abs/2612.04447) · Published 2026-12 · Added 2026-12-04
**Category:** Personalization & Recommender Systems · **Tags:** `re-ranking`, `autoregressive`, `generative-recommendation`, `transformer`, `serving-latency`, `business-rules`, `a-b-testing`, `e-commerce`, `shopee`

## TL;DR

Shopee built an autoregressive (AR) re-ranker that keeps **explicit per-candidate scores** so business formulas, rules and online control signals still work, feeding business coefficients in as model inputs and enforcing constraints with masks. An **Off-Diagonal Transformer (ODT)** removes candidate self-attention and candidate-side KV projections, which cuts compute and counters "self-loop dominance". On the Product Detail Page (PDP) it improved CTR GAUC by 0.53 pp and CVR GAUC by 0.79 pp at under 7.5 ms latency, with one-week A/B gains of 2.58–4.66% orders and 2.38–5.80% GMV across six regions.

## 1. Business context

- Generative/AR re-ranking scores each candidate given the items already placed, capturing list context that pointwise scoring misses.
- In e-commerce, re-ranking is also the execution layer for ranking formulas, business rules, traffic allocation, diversification and ads. These depend on explicit, adjustable item scores, so a generator that outputs only a permutation would force a rebuild of the pipeline.
- Cost: AR re-ranking evaluates all N candidates every round (N = 300, list length L = 16, hidden D = 128, so L ≪ D < N); candidate-side projection and attention dominate, and KV caching helps little in deeper layers.

## 2. Technical details

- **Business-controllable framework.** Ranking formulas, business coefficients and control signals are dense model inputs; dynamic attention masks encode AR dependencies and feasibility masks enforce business constraints. Multi-round prediction, score fusion, rule execution and selection run in one static TensorFlow graph (optimised with Grappler), with cross-round caching of round-invariant projections.
- **Self-loop dominance.** Strong sparse features (item IDs) made baseline attention concentrate on each candidate's own entry, re-using pointwise signal already modelled upstream.
- **ODT.** Candidates attend only to the growing selected context; candidate-side KV projections and self-loops are removed, while pointwise information flows through residual, FFN, prediction and gated paths. Per-round KV projection drops from O(ND²) to O(D²) and attention from O(N(N+L)D) to O(NLD).
- **Model.** Three-layer Transformer, D = 128, Dual Position Encoding; production baseline was a one-layer AR Transformer.

## 3. Impact — potential & realized

**Offline (request-level GAUC vs production).** 3-layer +0.25/+0.23 pp (CTR/CVR); + Dual Position Encoding +0.47/+0.44; + ODT +0.53/+0.79. Public-dataset ODT ablations: LibRerank Ad AUC +0.0066, Avito +0.0025, Alibaba Value-aware CVR AUC +0.0045 (smaller CTR gains). Replacing causal with identity attention cost −0.21/−0.37 pp, showing the generated context carries signal. ODT also scaled better with width (64→256: +0.11/+0.43 vs +0.05/+0.23 for vanilla).

**Online.** One-week tests, treatment at 3% of traffic vs two pooled baselines; order gains significant in every region (user-clustered 95% CIs above zero): PH +4.00% orders/+4.14% GMV, TH +2.68/+2.89, ID +2.58/+5.80, TW +3.87/+2.38, SG +4.66/+3.54, MY +2.73/+2.51; revenue +0.95% to +2.76%. Fully rolled out on PDP. A separate PH model-switch test isolating ODT: +0.87% order/UU, +2.98% GMV, +3.48% revenue. Daily Discover (Indonesia): +3.27% orders, +6.22% GMV, +4.23% revenue; fully deployed there.

**Serving.** Mean latency 6.76 ms, peak under 7.5 ms (L40S). Moving decoding and rules from CPU into one GPU graph cut end-to-end latency by more than 20% despite going from one to three layers. ODT reduced mean graph latency 8–17% in L4 stress tests.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Pragmatic engineering for getting AR re-ranking into a rules-heavy stack

Keeping the score interface is the decision most teams adopting generative re-ranking will face, and this paper shows one clean way to do it. ODT is a small, sensible attention change with a plausible inductive-bias story. From a measurement standpoint: 3% treatment arms for one week, against pooled baselines, with clustered CIs reported for orders but not GMV/revenue — reasonable, but expect some winner's-curse shrinkage at full rollout. The ODT ablation offline gains are tiny on CTR (+0.0004 GAUC in PH) yet online revenue moved +3.48%, which is a reminder that offline GAUC is a weak proxy.

### Similar / related work

- [**OneTrans-V2: Unifying Retrieval, Pre-rank, and Fine-rank with One Transformer in Industrial Recommender**](2026-10-13-arxiv-onetrans-v2-unified-transformer-recsys.md) (in this bank) — another industrial Transformer redesign constrained by serving cost.
- [**Balancing Multiple Objectives in Generative Recommendations with Adaptive Decoding**](2026-08-31-spotify-adaptive-decoding-multiobjective-generative-recsys.md) (in this bank) — controlling business objectives inside generative recommendation at decode time.

### Jargon buster

- **Re-ranking** — the last ranking stage, which orders a shortlist into the final displayed list.
- **Autoregressive re-ranking** — building the list one slot at a time, scoring candidates given the items already chosen.
- **GAUC** — AUC computed per request (or user) and averaged, so it measures ranking within each list.
- **KV projection** — computing attention keys and values; the costly part when every candidate is re-encoded each round.
- **Self-loop dominance** — attention mostly looking at the candidate itself instead of the list context.
- **GMV** — gross merchandise value, total value of goods sold.
