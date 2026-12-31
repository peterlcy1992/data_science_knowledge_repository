---
id: kuaishou-kad-pretrained-llms-industrial-generative-retrieval
title: "From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency"
source: "arXiv (cs.IR) — Liang, Chen, Ye et al. (Kuaishou Technology)"
url: "https://arxiv.org/abs/2612.48404"
published: "2026-12"
added: "2026-12-31"
category: personalization-recsys
tags: [generative-retrieval, semantic-ids, advertising, continued-pretraining, user-profiles, beam-search, online-ab-test, heterogeneous-effects]
novelty: 3
sourced_via: "full-text fetch"
---

# From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency

**Source:** [arXiv (cs.IR) — Liang, Chen, Ye et al. (Kuaishou Technology)](https://arxiv.org/abs/2612.48404) · Published 2026-12 · Added 2026-12-31
**Category:** Personalization & Recommender Systems · **Tags:** `generative-retrieval`, `semantic-ids`, `advertising`, `continued-pretraining`, `user-profiles`, `beam-search`, `online-ab-test`, `heterogeneous-effects`

## TL;DR

Kuaishou adapted a small open language model to pick candidate ads by writing out their ID codes. The system, KAD, teaches the model the ad catalogue with a few added weights, squeezes a long user profile into four tokens, and saves memory when generating hundreds of candidates. In a multi-week test on 10% of traffic, revenue in e-commerce advertising rose 2.23% and the order-payment rate rose 2.68%. Less active users gained the most. The paper gives no confidence intervals for the live results.

## 1. Business context

- **The job.** Retrieval picks a short list of ads for each user from a large inventory. A later stage ranks them.
- **Three obstacles.** A language model does not know what an ad's ID code means. Long user profiles are costly to read on every request. Generating hundreds of candidates takes a lot of GPU memory.
- **The bet.** An existing language model can be extended for this task without wiping out much of what it already knows.

## 2. Technical details

**Teaching the catalogue.** Each ad gets a three-part code called a semantic ID. The adaptation test uses Qwen3.5-0.8B as the base model.

- *Continued pretraining:* the original weights are frozen. Only 64 new channels in each of 17 layers, plus the new code vocabulary, are trained. The tasks include text to code, code to text, and lists of related items, mixed with 16% general-language examples.
- *Fine-tuning:* all weights are then trained to predict the next ad a user engages with.

**Using the profile.** A long text profile is compressed offline into four "soft tokens". A small gate decides, at every step, how much each token should count.

**Generating candidates.** Many candidate codes share one long user context and differ only in two or three tokens. The engine, GRBeam, keeps one shared state and recomputes the short endings.

**Serving.** Candidates are computed ahead of time and cached. The live request looks them up, then filters and ranks.

## 3. Impact — potential & realized

**Realized online: multi-week A/B test, about 40 million users**

| User group | Revenue | Order-payment rate |
|---|---|---|
| All | +2.23% | +2.68% |
| Low activity | +3.18% | +4.71% |
| Medium activity | +1.96% | +2.82% |
| High activity | +0.83% | +1.57% |

The system now serves all traffic in these ad scenarios.

**Realized offline: share of cases where the right ad is among 128 candidates**

| Change tested | Before | After |
|---|---|---|
| Fine-tuning only → full pretraining mix, then fine-tuning | 0.110 | 0.304 |
| No profile → profile in four gated tokens | 0.288 | 0.335 |
| Full profile as text (409 tokens) → four gated tokens | 0.301 | 0.335 |

The first row and the last two come from separate experiments.

- **Speed.** Reading the profile as text cut throughput from 85 to 52 requests per second. The gated version ran at 80.
- **Memory.** For two-part codes, GRBeam used 30 to 44% less peak GPU memory than a recent alternative, with at most 1.2% lower throughput.
- **General ability.** Before fine-tuning, four of five general benchmarks stayed close to the original model. One, C-Eval, fell by 4.3 points.

**Limits**

- The authors say matched training budgets and variance estimates are not available for the comparison of adaptation methods.
- The pretraining comparison does not isolate the effect of any single component.
- The live test compares the whole system with an incumbent that the paper does not describe.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — solid engineering, with one result worth stealing

**Why it scores a 3.** Generating ID codes is now common at large platforms. The added-channel training and the memory trick are useful refinements.

**The most useful number for a data scientist** is offline. Fine-tuning straight on engagement data reached 0.110. Teaching the model what the items *are* first brought it to 0.304. If your model must learn both item meaning and user taste from clicks, it will learn both badly.

**Where I would be careful**

- *No intervals on the live results.* With 40 million users the overall lift may well be precise, but revenue is heavy-tailed and the reader cannot check.
- *Smaller lifts for active users* fit a familiar pattern: the existing system already knows them well. The paper calls it a stronger benefit for the long tail. No test of the difference is reported.
- *Advertiser-side effects are not discussed.* A lift for one ad scenario can come from budget spent elsewhere.
- *General benchmarks were measured before full fine-tuning.* They do not describe the deployed model.

**What to do on Monday.** For your next ranking test, report lifts by activity level with intervals, and test the difference between groups directly. If your team is about to fine-tune a language model on clicks, first try a pass that only teaches it the catalogue.

### Similar / related work

- [**Generative Recommendation at Netflix with Semantic IDs**](2026-12-24-netflix-generative-recommendation-semantic-ids-llm.md) (in this bank) — semantic IDs with a language model at Netflix
- [**From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation**](2026-12-22-arxiv-kuaishou-s2t-po-session-to-token-credit-generative-recommendation.md) (in this bank) — generative recommendation at the same company
- [**ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos**](2026-12-30-bytedance-coldcast-generative-audience-index-cold-start-videos.md) (in this bank) — the reverse direction, from a video to its audience

### Jargon buster

- **Semantic ID** — A short sequence of codes for an item, built so that similar items share codes.
- **Generative retrieval** — Producing item codes with a model instead of searching an index of vectors.
- **Soft token** — A learned vector fed to a model in place of words.
- **Beam search** — Keeping the best few hundred partial outputs at each step of generation.
- **Hit@128** — How often the right answer is among the top 128 candidates.
