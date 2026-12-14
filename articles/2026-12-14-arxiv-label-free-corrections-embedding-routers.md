---
id: arxiv-label-free-corrections-embedding-routers
title: "Label-Free Corrections for Embedding Routers and Decision Models"
source: "arXiv (cs.LG) — Benjamin Jacob Bodner (independent researcher)"
url: "https://arxiv.org/abs/2612.17661"
published: "2026-12"
added: "2026-12-14"
category: llm-genai
tags: [embedding-routers, intent-classification, hubness, label-shift, traffic-prior, sinkhorn, test-time-adaptation, pre-registration, tool-selection, llm-routing]
novelty: 3
sourced_via: "full-text fetch"
---

# Label-Free Corrections for Embedding Routers and Decision Models

**Source:** [arXiv (cs.LG) — Bodner](https://arxiv.org/abs/2612.17661) · Published 2026-12 · Added 2026-12-14
**Category:** LLMs & Generative AI · **Tags:** `embedding-routers`, `intent-classification`, `hubness`, `label-shift`, `traffic-prior`, `sinkhorn`, `test-time-adaptation`, `pre-registration`, `tool-selection`, `llm-routing`

## TL;DR

Embedding routers (intent routers, zero-shot classifiers, tool selectors) send each query to the closest option, and a few "hub" options win far more often than they should. Re-scoring options using an unlabelled bank of past queries fixes a share of those errors: in a pre-registered study on four intent datasets, kNN smoothing added about 6 points for open encoders and test-time template adjustment (T3A) about 8 (both exploratory). But "balancing" corrections that even out how often each option is picked backfire on skewed traffic — Sinkhorn lost about 19 points once the busiest intent drew 16–27× the mean share — unless given the real traffic prior.

## 1. Business context

- **The setting.** Many deployed systems pick one of K options by embedding similarity: intent routers (message vs short intent descriptions), zero-shot classifiers, tool selectors. They're cheap to extend — a new option is one sentence of text.
- **The characteristic mistake.** In high-dimensional embedding spaces some points are nearest neighbours of far too many queries. At K = 150 on CLINC150, the busiest intent is picked 59–94 times depending on the encoder, against a true count of 30.
- **The question.** How much do label-free corrections help, and when do they hurt? And — because "corrections with many knobs make lucky wins easy to report" — the author froze hypotheses, hyperparameters and analysis code before scoring test data, and tags every result with an evidence tier.

## 2. Technical details

- **Corrections tested** (all use a bank of 5,000 unlabelled past queries in the main study; none reads a label when routing): centring (subtract the mean query embedding), ZCA whitening, option prior, CSLS, inverted softmax, centring + inverted softmax, Sinkhorn (decides the test batch jointly), plus kNN smoothing (found later by a validation screen) and T3A (added after review). CSLS, inverted softmax, centring + IS and Sinkhorn are "balancing" corrections; centring, whitening and the option prior are "shift" corrections.
- **Models.** Main study: five open encoders (BGE-small, BGE-large, E5-large, GTE-large, ModernBERT-embed) and three embedding APIs (OpenAI text-embedding-3-large/-small, Google gemini-embedding-2), on CLINC150, BANKING77, HWU64 and MASSIVE. Extended post hoc, on development splits, to 29 later models including open and hosted LLM "decision models".
- **Skew experiments.** Traffic resampled with a Zipf prior (exponent 0 = even to 1.5), in three steps of increasing control.
- **Prior estimate.** A label-free estimate of the traffic prior — the share of centring's picks over the bank.

## 3. Impact — potential & realized

**Measured:**
- kNN smoothing: +5.89 points on average for open encoders, significantly better than raw in 20/20 encoder–dataset pairs; +3.54 on API encoders. T3A: +7.88. Centring: +2.25, never significantly worse than raw for an open encoder on these datasets.
- Gains grow with the number of options (pre-registered H1 held: +0.9 points at K = 8 to +3.5 at the full set for open encoders) and, post hoc, roughly track headroom (the raw router's error). On two skewed follow-up datasets the gain did *not* grow with K.
- Skewed traffic: balancing corrections without a prior lose heavily (Sinkhorn about −19 points at 16–27× skew; some corrections lose up to 50 points at Zipf s = 1.5). Sinkhorn given the true prior kept gaining at every skew level; adding the log prior to the other balancing corrections "is not enough". The label-free prior estimate closed 86–95% of the gap to the true prior at s = 1 but cost accuracy on even traffic.
- Decision models: hosted LLMs reach 95.2–97.8% raw on CLINC150 (vs 80.91% for open encoders) and no correction gained a point on average across 10 hosted models; small open decision models (≤4B) gained +3.9 with kNN smoothing and +5.2 with the training label prior.
- Most pre-registered predictions about hubs *themselves* failed (e.g. that corrections would reduce hosted models' over-picking, H9).

**Recipe (not validated end to end, per the author):** option text first; centring as the default when the prior is unknown (it too loses under strong skew); T3A or kNN smoothing for accuracy; give the correction the traffic prior where it's known.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Known tricks, unusually honest measurement

The corrections come from cross-lingual retrieval and test-time adaptation, and the skew failure is plain label shift. What earns a place in a DS bank is the method: pre-registration, evidence tiers, a ledger of which predictions failed. That's the experimentation discipline applied to an ML component, and the central lesson — any correction that pushes toward "even" picks will hurt when real traffic isn't even — is something a data scientist checks with a traffic histogram before shipping.

### Similar / related work

- [**Policy Learning via Active Preference Collection with Applications to AI Prompt Routing**](2026-11-30-arxiv-active-preference-collection-llm-prompt-routing.md) (in this bank) — routing with labels collected actively rather than label-free.
- [**How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router**](2026-12-10-databricks-unity-gateway-smart-router-coding-agents.md) (in this bank) — a production router of the kind these corrections target.
- [**Word Translation Without Parallel Data**](https://arxiv.org/abs/1710.04087) — Conneau et al.; origin of CSLS hub reduction.

### Jargon buster

- **Hub / hubness** — In high dimensions, a few points are close to far too many others; in a router, an option that "wins" too often.
- **Label shift** — The mix of true classes changes between where a method was tuned and where it's used.
- **Sinkhorn balancing** — Re-scaling a score matrix so each option receives a target share of picks (even by default).
- **Pre-registration** — Fixing hypotheses and analysis before seeing the test data, so wins can't be cherry-picked.
- **T3A** — Test-time template adjustment: updates each class's prototype from confident unlabelled test queries.
