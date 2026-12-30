---
id: bytedance-coldcast-generative-audience-index-cold-start-videos
title: "ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos"
source: "arXiv (cs.IR) — Li, Liu, Zhang & Zhang (ByteDance)"
url: "https://arxiv.org/abs/2612.46318"
published: "2026-12"
added: "2026-12-30"
category: personalization-recsys
tags: [cold-start, generative-retrieval, semantic-ids, audience-targeting, two-sided-experiment, displacement, offline-evaluation, e-commerce, short-video]
novelty: 3
sourced_via: "full-text fetch"
---

# ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos

**Source:** [arXiv (cs.IR) — Li, Liu, Zhang & Zhang (ByteDance)](https://arxiv.org/abs/2612.46318) · Published 2026-12 · Added 2026-12-30
**Category:** Personalization & Recommender Systems · **Tags:** `cold-start`, `generative-retrieval`, `semantic-ids`, `audience-targeting`, `two-sided-experiment`, `displacement`, `offline-evaluation`, `e-commerce`, `short-video`

## TL;DR

A new shopping video has to be shown to someone before anyone can react to it. ByteDance's ColdCast reads the video's transcript and product details, predicts which audience groups will click or buy, and files the video under those groups every hour. In a replay of 7,235 videos with no feedback, the share matched to an audience that later clicked rose from 0.51% to 0.78%. In a 20-day experiment, the share of videos with a sale within a week rose 2.40%, while spending per user fell 0.57% across all recommended commerce videos. The careful accounting for videos that lose their place is the best part.

## 1. Business context

- **The problem.** Most new videos in the sample had no recorded feedback when they entered the system. First impressions decide whether a creator gets a sale and whether the platform learns anything.
- **The approach.** Usual systems start from a user and look for videos. This one starts from a video and looks for its audience.
- **The trade-off.** Places in each audience's list are limited. A better slot for one video means a worse one for another.

## 2. Technical details

**How it works**

- User behaviour is compressed into three-part audience codes, giving 262,144 possible groups.
- A two-billion-parameter language model (Qwen3-VL, text only) reads the transcript, description and product details. It writes the codes of likely clickers or buyers.
- Predictions are turned into lookup lists every hour. A user request reads a list and never calls the model.
- Operators estimate about two hours from publication to first being searchable.

**Three fair-comparison steps.** The baseline is a standard two-tower model (DSSM).

- *Equal storage:* both indexes get the same number of entries.
- *Equal list lengths:* a model can also win by placing entries in busy groups, so lists are cut to the same length for each group and hour.
- *Displacement:* only some videos switch to the new model, and the replay counts what the other videos lose.

**The live test.** It ran for 20 days with 10% of traffic per arm. Users and creators were randomized independently, and new-video delivery stayed within matching arms. This limits one group's purchases from affecting the other. The treatment included the new index plus two vector-search routes.

## 3. Impact — potential & realized

**Realized offline: the gain shrinks as the comparison gets fairer**

| Comparison of click recall | Gain over the two-tower model |
|---|---|
| Equal storage | +0.44 points (2.07% vs 1.63%) |
| Equal list lengths as well | +0.21 points |

- In a replay of one million inputs, losses on other videos offset 71% of the gain when lists hold five videos, and 31% when they hold 70.
- With a two-hour delay, the offsets rise to 85% and 43%.

**Realized online (change against control, no confidence intervals reported)**

| Measure | Change |
|---|---|
| Videos with a sale within 7 days | +2.40% |
| Videos with no views after 7 days | −6.45% |
| Spending per user, first distribution stage | +6.25% |
| Spending per user, all recommended commerce videos | −0.57% |
| Paid orders per user, all recommended commerce videos | −0.33% |

**Limits stated by the authors**

- The test measures all three retrieval routes together, so it cannot isolate the language model.
- The replay uses past exposure, and videos can only be matched to audiences that were shown them.
- Videos can cross between groups once they leave the new-video stage.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — the evaluation is better than the headline

**Why it scores a 3.** Audience codes and generative retrieval are both established. Predicting the audience from the video is a neat reversal. The displacement accounting is what others should copy.

**Read both spending numbers.** "+6.25%" is the stage the new system controls. "−0.57%" is closer to what the business earns. A team that reported only its own surface would have called this a clear win.

**Where I would be careful**

- *No intervals.* A 0.57% drop in spending could be noise, and so could a 2.40% rise in videos with a sale.
- *A small base.* Even the better model matches under 1% of brand-new videos on its first prediction.
- *Helping creators may pay off later.* A 20-day test cannot show whether more early sales keep creators posting.

**What to do on Monday.** For any ranking change that favours some items, add one line to the readout: what happened to the items that lost their place?

### Similar / related work

- [**One-Sided Randomization in Two-Sided Platform Experiments: Which Side Should be Randomized?**](2026-11-13-arxiv-one-sided-randomization-two-sided-platforms-which-side.md) (in this bank) — choosing which side of a market to randomize
- [**The Double Diagonal Estimator: Reducing Bias in Two-Sided Marketplace Experiments**](2026-11-03-arxiv-double-diagonal-estimator-two-sided-marketplace-experiments.md) (in this bank) — estimating effects when both sides are randomized
- [**Generative Recommendation at Netflix with Semantic IDs**](2026-12-24-netflix-generative-recommendation-semantic-ids-llm.md) (in this bank) — item codes generated by a language model

### Jargon buster

- **Cold start** — Recommending an item before anyone has interacted with it.
- **Two-tower model** — A common retrieval model that scores users and items separately, then compares them.
- **Recall** — The share of the relevant items or audiences that the system found.
- **Displacement** — One item's gain that comes from pushing another item out.
- **Gross merchandise value (GMV)** — The total value of goods sold.
