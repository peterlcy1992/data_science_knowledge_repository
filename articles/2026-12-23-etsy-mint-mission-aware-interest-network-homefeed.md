---
id: etsy-mint-mission-aware-interest-network-homefeed
title: "Improving Both Active and New Shopping Mission Engagement with Lightweight Interest Modeling"
source: "arXiv (cs.IR) — Xu et al. (Etsy)"
url: "https://arxiv.org/abs/2612.35836"
published: "2026-12"
added: "2026-12-23"
category: personalization-recsys
tags: [etsy, home-feed, ranking, deep-interest-network, multi-task-learning, discovery, shopping-missions, recency-embeddings, latency, online-ab-test]
novelty: 3
sourced_via: "full-text fetch"
---

# Improving Both Active and New Shopping Mission Engagement with Lightweight Interest Modeling

**Source:** [arXiv (cs.IR) — Xu et al. (Etsy)](https://arxiv.org/abs/2612.35836) · Published 2026-12 · Added 2026-12-23
**Category:** Personalization & Recommender Systems · **Tags:** `etsy`, `home-feed`, `ranking`, `deep-interest-network`, `multi-task-learning`, `discovery`, `shopping-missions`, `recency-embeddings`, `latency`, `online-ab-test`

## TL;DR

Etsy's HomeFeed has to serve what a buyer is shopping for now and also spark something new. MINT extends the Deep Interest Network with several attention heads over product categories, recency embeddings, a separate interest tower per type of action, and separate click tasks for "active" and "new" shopping missions. In a 7-day A/B test against a wide-and-deep ranker, users with an engaged click rose 3.95% on active missions and 4.16% on new ones, at near-identical latency (p95 81.7 ms against 81.1 ms). The purchase metric was +0.57% with an interval of −4.5% to +5.6%, so no purchase effect was established. The model is deployed. Accepted at WSDM 2027.

## 1. Business context

- **The setting.** A home feed is a discovery surface. Buyers arrive with an ongoing purchase in mind and also browse for ideas.
- **The tension.** Traditional ranking favours items that match recent activity. That serves *active missions* and underserves *new missions*, meaning categories the buyer has not touched lately.
- **The cost problem.** Sequence models capture evolving interests well but add serving latency and compute. Etsy asks whether both goals can improve without them.
- **How missions are defined.** Intent cannot be observed, so Etsy uses a proxy: a category is active if the buyer interacted with it in the past three months, and new otherwise. The authors say there is no universal rule for the window.

## 2. Technical details

**Starting point.** Deep Interest Network (DIN) scores each past action by its relevance to the candidate item, using a small neural network as the attention function.

**Four additions**

1. **Category-level, multi-head interests.** Three attention heads per tower work on product-category (taxonomy) embeddings, giving several interest vectors rather than one.
2. **Recency embeddings.** The time since each action is bucketed and embedded, and enters both the attention and the pooled vector.
3. **Parallel towers.** Clicks, favorites, searches, carts and purchases each get their own tower.
4. **Mission-gated tasks.** Active-mission clicks and new-mission clicks are separate prediction tasks. In training, an if-else gate sends each candidate to exactly one of them. Favorite, cart and purchase are three further tasks.

At serving time the task scores are combined in a weighted sum. Combining the click scores with or without the gate performed about the same offline, so the gate's benefit comes from training.

**Training.** 28 days of mobile HomeFeed activity, with the last day used for validation. Category vocabulary of 4,096 with 16-dimensional embeddings; recency embeddings of 8 dimensions.

**Offline comparison.** Relative change in NDCG@10 against the production ranker, on next-day data.

| Model | New-mission click | Active-mission click | Overall |
|---|---|---|---|
| DIN, one click task | −0.49% | +1.36% | +0.30% |
| DIN, split click tasks | +4.81% | +1.49% | +1.39% |
| DIEN | +6.25% | +1.04% | +2.11% |
| DMIN | +6.62% | +1.29% | +2.17% |
| Transformer, one-directional | +6.91% | +1.80% | +2.38% |
| MINT without multi-head | +5.59% | +0.58% | +1.61% |
| MINT without recency | +6.28% | +1.26% | +2.04% |
| **MINT** | **+7.24%** | **+2.21%** | **+2.75%** |

## 3. Impact — potential & realized

**Realized: 7-day online test on mobile HomeFeed, randomized by user**

| Metric | Change | 95% CI |
|---|---|---|
| Users with an active-mission engaged click | +3.95% | [+3.0%, +4.9%] |
| Users with a new-mission engaged click | +4.16% | [+3.3%, +5.0%] |
| Users with a high purchase-intent click | +4.55% | [+3.5%, +5.6%] |
| Users favoriting a listing | +1.92% | [+0.7%, +3.2%] |
| Mean HomeFeed purchase rate | +0.57% | [−4.5%, +5.6%] |

- **Latency was close to unchanged.** Median 38.3 ms against 37.9 ms, and p95 81.7 ms against 81.1 ms. The paper describes cost as comparable.
- **Secondary metrics** are described as improved (more site-wide favorites, fewer exits after HomeFeed impressions, higher click-through on both mission types), without figures.
- **Deployed** in Etsy's HomeFeed ranking.

**Scope the authors set.** They say explicitly that MINT is not meant to replace advanced sequential architectures.

**Potential.** Splitting a click objective by "familiar" and "new" category is a small change any multi-task ranker can try. In the offline table it did most of the work for new-mission clicks: DIN went from −0.49% to +4.81% with that change alone.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — known parts, sensibly combined; the split click objective is the piece worth copying

**What is new.** Multi-head interests, time buckets and per-action towers all have precedents, which the paper cites. The useful idea is defining the mission split and giving each side its own loss.

**Read the table by row, not by headline.** Splitting the click task takes plain DIN from +0.30% to +1.39% overall. The rest of the architecture adds another 1.36 points. If you can do only one thing, change the objective first.

**Caveats**
- *Purchases are unresolved.* The interval runs from −4.5% to +5.6%, so a 7-day test could not have detected a realistic effect. The honest summary is "more engagement, purchase impact unknown".
- *New-mission clicks are not new missions.* A click in a category untouched for three months is a proxy. Whether buyers go on to shop there is the outcome that matters for lifetime value, and it is not reported.
- *Novelty effects.* Seven days is short for a feed that suddenly shows more unfamiliar categories.
- *Offline gaps between the top models are small and come without intervals:* +2.75% against +2.38% for the one-directional Transformer.

**Who should care.** Marketplace teams on wide-and-deep or DIN-style rankers who cannot afford a sequence model. Pair the launch with a longer holdout on category breadth and repeat purchase.

### Similar / related work

- [**Our Early Journey to Transform Instacart's Discovery Recommendations with LLMs**](2026-09-02-instacart-llm-discovery-shopping-hub.md) (in this bank) — tackles discovery with a generative pipeline rather than a ranking objective
- [**Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs**](2026-12-15-etsy-human-aligned-multimodal-llm-search-relevance.md) (in this bank) — another recent Etsy production system, on search relevance
- [**Deep Interest Network**](https://arxiv.org/abs/1706.06978) — the candidate-aware attention model that MINT extends
- [**DIEN**](https://arxiv.org/abs/1809.03672) — adds recurrent interest evolution to DIN; one of the offline baselines

### Jargon buster

- **Active / new mission** — Etsy's split between categories a buyer interacted with in the last three months and all others.
- **Deep Interest Network (DIN)** — A click model that weights a user's past actions by their relevance to the item being scored.
- **Multi-task learning** — Training one model on several targets at once, such as clicks, carts and purchases.
- **Wide-and-deep network** — A ranker that combines a simple linear part with a neural network; here, the production baseline.
- **NDCG@10** — A ranking score that rewards placing the items users engage with near the top ten.
- **p95 latency** — The response time that 95% of requests beat.
