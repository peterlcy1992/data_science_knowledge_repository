---
id: arxiv-meituan-ceos-cross-entry-order-supervision-cvr
title: "Beyond the Click Path: Cross-Entry Order Supervision for Conversion Rate Prediction"
source: "arXiv (cs.IR) — Wang, Zhu, Wang & Wang (Meituan)"
url: "https://arxiv.org/abs/2612.33820"
published: "2026-12"
added: "2026-12-22"
category: personalization-recsys
tags: [conversion-rate-prediction, esmm, multi-task-learning, click-attribution, calibration, label-definition, auxiliary-supervision, advertising, online-ab-test, meituan]
novelty: 3
sourced_via: "full-text fetch"
---

# Beyond the Click Path: Cross-Entry Order Supervision for Conversion Rate Prediction

**Source:** [arXiv (cs.IR) — Wang, Zhu, Wang & Wang (Meituan)](https://arxiv.org/abs/2612.33820) · Published 2026-12 · Added 2026-12-22
**Category:** Personalization & Recommender Systems · **Tags:** `conversion-rate-prediction`, `esmm`, `multi-task-learning`, `click-attribution`, `calibration`, `label-definition`, `auxiliary-supervision`, `advertising`, `online-ab-test`, `meituan`

## TL;DR

On a multi-entry platform a user may see an item in one place, skip it, and buy it later through search or a detail page. Click-attributed conversion models label that exposure a negative. Meituan's CEOS adds an auxiliary head, trained on un-clicked exposures, that predicts these "cross-entry orders", and ties it to the click path with a consistency loss. The head is dropped at serving, so the score and its cost do not change. On the largest business, conversion-rate (CVR) AUC rose from 0.7812 to 0.7874 and calibration deviation fell from 2.43% to 1.48%. One-week A/B tests on three businesses lifted revenue 2.3–4.1% and *attributed* GMV 3.8–6.6%. The authors note that this is not incremental lift.

## 1. Business context

- **What CVR scores do.** They drive both ranking and billing in industrial recommenders and ads.
- **The attribution rule.** Under click attribution an exposure counts only if it was clicked and the order was credited to it. The authors call this "a settlement rule and only a proxy for interest".
- **The missing cell.** Cross click with order and there are four cases. The problem case is *un-clicked but ordered*: click-space training gives it the same target as no interest at all.
- **How common it is.** Un-clicked orders outnumber clicked ones by 6.1, 4.2 and 5.7 to 1 on the three businesses. For business A only one order in seven is attributed.
- **Prior state.** ESMM and its successors repair labels *within* clicked exposures. Multi-attribution learning redistributes credit among clicked touchpoints. Neither has a place for an order with no click.

## 2. Technical details

**The identity.** The chance that an exposure leads to an order splits exactly in two:

P(order) = P(click)·P(order | click) + P(no click)·P(order | no click)

Click-chain models estimate only the first term. CEOS also trains the second.

**Architecture.** A shared backbone with three heads:
- a click head, trained on all exposures;
- a conversion head, trained on clicked exposures;
- an auxiliary un-clicked-order head, trained on un-clicked exposures, where cross-entry orders "become positives for the first time".

**Loss.** Binary cross-entropy for each head, plus a decomposition-consistency term that makes the recombined probability match the observed order label on all exposures. Weights are 1 for conversion, 0.5 for the auxiliary head and 0.3 for consistency.

**Serving.** Still click probability × conversion probability, identical in form to ESMM. Settlement and bidding logic are untouched.

**How the signal reaches the served score.** Two channels: the consistency loss, which the authors describe as "calibration, not routing", and the shared backbone, which carries most of the gain.

**Setup.** Production logs with 30M, 400K and 170K daily exposures; a 7-day attribution window; 30 training days. Three backbones (MMoE, PLE, HoME) are each trained with the ESMM and CEOS objectives on the same data and features, averaged over three seeds.

## 3. Impact — potential & realized

**Offline (realized)**
- CVR AUC rose by 0.0051–0.0062 on every backbone and business, and calibration deviation fell by 0.9–1.3 points.
- The click head was unchanged within seed noise.

| Ablation, business A, HoME | CVR AUC gain vs ESMM | Calibration deviation |
|---|---|---|
| Full CEOS | +0.0062 | 1.48% |
| No consistency loss | +0.0047 | 1.64% |
| No shared backbone | +0.0011 | 2.31% |
| Order labels shuffled among un-clicked rows | +0.0006 | 2.19% |
| Clicked positives duplicated to the same count | +0.0013 | 2.09% |

The shuffled-label and duplicated-positive controls indicate the gain comes from the cross-entry labels, not from an extra head or more positives.

**Online (realized).** One week, 5% / 5% user-level split, against the deployed ESMM control.

| Business | Revenue | Attributed GMV | Calibration deviation |
|---|---|---|---|
| A | +2.3% | +6.6% | 2.4% → 1.5% |
| B | +4.1% | +3.8% | 3.1% → 2.0% |
| C | +3.9% | +5.2% | 2.9% → 1.8% |

- The stated minimum detectable effect is 0.9% on revenue. Confidence intervals are not reported.
- On business A the revenue lift rose with a user's historical share of cross-entry orders: +1.1%, +1.9% and +3.4% from the bottom to the top tercile.
- The GMV metric is "attribution-based, not the incremental lift of a holdout design".

**Potential.** The expected gain can be gauged before training, from the ratio of un-clicked to clicked orders in the logs. The authors plan to extend the idea to weaker signals such as add-to-cart and repeat visits.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a cheap label fix that stops treating "saw it here, bought it elsewhere" as a non-buyer

**What is new.** Training on the full exposure space is ESMM's idea, and auxiliary heads dropped at serving are common. The new part is small and sharp: write out the probability identity, notice the term nobody trains, and train it. The controls are better than usual for this genre, especially the shuffled-label null. A clean 3.

**The question a data scientist should ask.** Someone who buys without clicking was probably going to buy anyway. Teaching the ranker to favour such users should raise *attributed* sales almost mechanically, because the ad is now shown to people already on their way to a purchase. The authors are candid that their GMV is not incremental, but the tercile result, with the largest lift among users who most often buy elsewhere, fits that story as well as it fits theirs. A holdout or ghost-ads test would tell them apart.

**Other cautions**
- A 0.9% minimum detectable effect looks optimistic for businesses with 170K–400K daily exposures and 5% arms. I would want intervals.
- "Order in any entry within seven days" is a broad positive label. In frequent-purchase categories like food delivery, some matches are coincidence.

**What I would copy.** The premise audit: count un-clicked orders relative to clicked ones before building anything. If the ratio is low, skip it.

### Similar / related work

- [**To Catch an Uplift: Measuring the Impact of Ads on Netflix**](2026-12-08-netflix-ghost-ads-measuring-ad-uplift.md) (in this bank) — the incremental measurement that would settle whether these gains are causal
- [**When Early Offline Evaluation Rejects Better Conversion Models**](2026-12-09-arxiv-early-offline-evaluation-rejects-better-conversion-models.md) (in this bank) — another case where how conversion labels arrive distorts model evaluation
- [**From Clicks to Conversions: Architecting Shopping Conversion Candidate Generation at Pinterest**](2026-09-21-pinterest-shopping-conversion-candidate-generation.md) (in this bank) — moves from click to conversion signals at the retrieval stage
- [**Hierarchical GTV Estimation: Bridging the Gap between Container-Level Ranking and Item-Level Conversion**](2026-10-26-meituan-hierarchical-gtv-estimation-hge.md) (in this bank) — related value-estimation work from the same company
- [**ESMM: Entire Space Multi-Task Model**](https://arxiv.org/abs/1804.07931) — the click-chain model that serves as control and that CEOS reduces to

### Jargon buster

- **CVR (conversion rate)** — The probability that a click leads to an order.
- **ESMM** — A model that learns click and click-then-buy probabilities over all exposures to get at conversion rate.
- **Click attribution** — A billing rule that credits an order to an ad or slot only if the user clicked there.
- **Cross-entry order** — An order for an item shown in one place but bought through another, without a click on the first.
- **PCOC** — Predicted conversions divided by observed conversions; 1 means perfectly calibrated in aggregate.
- **Incremental lift** — Sales that would not have happened without the ad, as opposed to sales credited to it.
