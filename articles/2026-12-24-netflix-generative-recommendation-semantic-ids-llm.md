---
id: netflix-generative-recommendation-semantic-ids-llm
title: "Generative Recommendation at Netflix with Semantic IDs"
source: "Netflix Tech Blog — Oh et al."
url: "https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4"
published: "2026-12-19"
added: "2026-12-24"
category: personalization-recsys
tags: [netflix, semantic-ids, generative-recommendation, cold-start, llm, beam-search, multi-token-prediction, serving-throughput, offline-evaluation]
novelty: 3
sourced_via: "full-text fetch"
---

# Generative Recommendation at Netflix with Semantic IDs

**Source:** [Netflix Tech Blog — Oh et al.](https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4) · Published 2026-12-19 · Added 2026-12-24
**Category:** Personalization & Recommender Systems · **Tags:** `netflix`, `semantic-ids`, `generative-recommendation`, `cold-start`, `llm`, `beam-search`, `multi-token-prediction`, `serving-throughput`, `offline-evaluation`

## TL;DR

Netflix teaches an 8-billion-parameter language model to recommend titles by generating a short code, a "semantic ID", learned from each title's content. It compares writing the code one token at a time with predicting all four tokens at once. One at a time ranked titles better (+2.0% overall, +7.3% for discovery) and cost 62% less to train. All at once served about 75% more requests per second. Against Netflix's earlier model without these codes, accuracy on brand-new titles rose 77.3%. All results are offline; online tests are listed as a next step.

## 1. Business context

- **The cold-start problem.** A new show has a synopsis and a cast but almost no viewing history, so history-based recommenders struggle to find its audience.
- **The aim.** One language model that both recommends titles and answers questions about them.
- **The trade-off to settle.** Two ways of producing the codes differ in quality, training cost and serving speed.

## 2. Technical details

**Semantic IDs.** Each title becomes four learned tokens derived from its content. Early tokens capture broad similarity and later ones refine it, so a new thriller can share the start of its code with thrillers the model already knows.

**One model, several jobs.** The tokens join the vocabulary of Qwen3-8B. Training mixes recommendation examples, questions about titles built from metadata, and general instructions. The normal text output layer replaces an earlier catalog-sized ranking layer.

**Two ways to generate a code**

- **One token at a time (autoregressive).** Each token depends on the previous ones. Beam search keeps several candidates, and decoding is restricted to titles eligible for that request.
- **All at once (multi-token prediction).** Four output layers predict in parallel from the same context. This is faster, but tokens that look fine separately may not form a good code. An added training objective rewards ranking the whole correct code above alternatives.

**Training efficiency.** Examples are packed to avoid padding, memory use is reduced for the large vocabulary, and training state is spread better across GPUs.

## 3. Impact — potential & realized

**Realized offline: one at a time, relative to all at once (8B model)**

| Measure | Change |
|---|---|
| Overall ranking (nMRR) | +2.0% |
| Discovery: titles the member never watched | +7.3% |
| New-title ranking | −0.8% |
| Accuracy on questions about titles | +2.0% |
| Training cost | −62% |

Predicting all at once handled about 75% more requests per second. Netflix chose one at a time as its default for this setup.

**Realized offline: full system against the earlier model without semantic IDs**

- +77.3% on new titles, the largest gain.
- Training about 2.8 times faster at 73% lower cost, from model and systems changes together.
- **A cost.** After fine-tuning, the model did *worse* on instruction-following and general-knowledge tests. A reinforcement learning stage then improved instruction following (IFEval +12.8%). The post does not say whether general knowledge recovered.

**Tasks did not help each other.** Training on content questions improved those answers a lot and left ranking nearly unchanged.

**Not reported.** Absolute metric values, confidence intervals and any online result.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — known building blocks, with a rare side-by-side of the two decoding choices

**What is new.** Semantic IDs date from 2023 and are now common. The contribution is a comparison that holds the codes and data mixture fixed and changes only how they are decoded, with training and serving costs next to quality.

**How to read the headline**

- *+77.3% bundles everything:* semantic IDs, training changes and removal of the old ranking layer. It is a relative gain on an offline metric from an undisclosed base. A small base makes a big percentage easy.
- *For new titles, the decoding choice barely matters* (−0.8%). The content-derived code is the likelier source of the cold-start gain.
- *Offline replay favours what members were shown.* New titles that were never displayed cannot be scored as hits, so an online test matters more here than usual.

**The honest negative result is useful.** Adding recommendation tokens made the model a worse language model. If your product also relies on it for conversation, put general-language tests in your launch criteria.

**What to do on Monday.** If cold start is your problem, try content-derived codes before debating decoders. Choose parallel decoding only if serving throughput is the real constraint.

*This entry is written from the blog post in full. The linked paper (arXiv 2610.15864) has further detail that I did not use.*

### Similar / related work

- [**Deploying Semantic ID-based Generative Retrieval for Large-Scale Podcast Discovery at Spotify**](2026-08-30-spotify-semantic-id-generative-retrieval-podcasts.md) (in this bank) — the same kind of content code, deployed for podcast discovery
- [**Personalized LLM Recommendation with Semantic IDs: Autoregressive Beam Search vs. Multi-Token Prediction**](https://arxiv.org/abs/2610.15864) — the full paper behind this post
- [**Better & Faster Large Language Models via Multi-token Prediction**](https://arxiv.org/abs/2404.19737) — origin of the parallel output layers

### Jargon buster

- **Semantic ID** — A short sequence of learned codes that describes an item, so similar items get similar codes.
- **Cold start** — Recommending an item or serving a user with little or no history.
- **Autoregressive** — Producing output one piece at a time, each piece depending on the earlier ones.
- **Beam search** — Keeping several partial answers alive and extending the best ones.
- **nMRR** — Normalized mean reciprocal rank: higher when the right title appears nearer the top.
- **Constrained decoding** — Allowing the model to output only valid codes.
