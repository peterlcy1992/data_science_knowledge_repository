---
id: meituan-mt-star-spatiotemporal-generative-recommendation
title: "MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services"
source: "Meituan (arXiv cs.IR)"
url: "https://arxiv.org/abs/2611.36946"
published: "2026-11"
added: "2026-11-30"
category: personalization-recsys
tags: [generative-retrieval, semantic-ids, rq-vae, geospatial, local-services, preference-optimization, ppo, beam-search, poi-recommendation, ab-test, meituan]
novelty: 3
sourced_via: "full-text fetch"
---

# MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services

**Source:** [Meituan (arXiv cs.IR)](https://arxiv.org/abs/2611.36946) · Published 2026-11 · Added 2026-11-30
**Category:** Personalization & Recommender Systems · **Tags:** `generative-retrieval`, `semantic-ids`, `rq-vae`, `geospatial`, `local-services`, `preference-optimization`, `ppo`, `beam-search`, `poi-recommendation`, `ab-test`, `meituan`

## TL;DR

Meituan's hotel engine now retrieves candidates by generating semantic IDs (SIDs) whose prefixes encode both co-interaction structure and geographic proximity. A 0.5B decoder learns new business tokens in two stages and is then tuned with a beam-aware PPO variant that also pushes down out-of-range candidates. Offline, Order-Recall@30 is 35.79% higher than a DSSM dense retriever and the out-of-range share of the top 30 falls from 6.43% to 2.57%. Online, UV_CTCVR rises 0.26% and order count 1.74% (both p<0.05). MT-STAR is fully deployed across Meituan's hotel business.

## 1. Business context

In local-life services, relevance depends on place and time. Meituan's hotel engine retrieves points of interest (POIs) relative to a geographic anchor: a destination landmark in landmark search, or the user's location in keyword-free search. Preferences and time also shift what is relevant.

Generative recommendation (GR) encodes each item as a short code sequence (a SID) and decodes it token by token with beam search. The paper names three challenges in applying it here:
- **Structure after quantization.** Mixing text, behaviour and geography in one embedding does not guarantee the discrete codes keep those relations. Early SID prefixes decide which candidate groups survive decoding.
- **New tokens with no meaning.** Business tokens (IDs, context codes) have no pretrained meaning, and item-level feedback leaves contextual preferences implicit.
- **Beam search vs. preferences and accessibility.** A finite beam can drop a preferred POI before its full SID is scored. Geographic constraints must not punish genuine positive interactions.

## 2. Technical details

**(a) CoGeo-SID — collaborative-geospatial semantic IDs.**
- *Collaborative text embedding:* Qwen3-Embedding-8B fine-tuned contrastively on collaborative POI pairs, with Matryoshka representation learning; a low-dimensional prefix is used.
- *Geo embedding (G-MSF):* multi-scale Fourier features of city-local coordinates plus a city embedding. Its cosine similarity is regressed onto a multi-scale Gaussian kernel of Haversine distance, so nearby POIs score higher.
- *RQ-VAE with two relation losses on coarse codebook levels only* (fine levels keep POI-specific detail): a bidirectional collaborative contrast (in-batch InfoNCE both ways) and a distance-weighted geospatial alignment that pulls codewords of nearby POIs together, weighted by exp(−distance/scale).
- SID layout: a fixed city marker plus three RQ levels of 1,024 codewords each.

**(b) Progressive contextual preference learning.**
- *Token alignment:* train only the new token representations, with pretrained weights frozen, on conditional-generation examples linking POI descriptions, location and request context to business tokens.
- *Behavioural modeling:* unfreeze and train request-conditioned SID generation (weighted next-token prediction). Auxiliary heads predict attributes of the target POI and request from the pre-SID state; their weight is ramped in over training.

**(c) BGPO — beam-guided preference optimization.**
- *Candidates:* current-policy beam search, plus clicked or ordered SIDs the beam missed.
- *Path-level credit:* softplus pairwise loss of every positive vs. non-positive complete-path log-probability.
- *Token-level credit:* build a prefix tree of the request's positive SIDs. For each negative, find its first token that leaves the tree and compare it with a token that stays on a positive path.
- These losses are not optimized directly. Their negative gradients (old policy frozen) become fixed token-level advantages inside a clipped PPO objective. Path credit is broadcast to all tokens; token credit applies only at the first divergent position.
- *Geographic Accessibility (GA) loss:* each request gets a range estimated from distances to its observed positives and from historical distances for similar location, time and request type. A sequence-level unlikelihood term lowers the probability of out-of-range non-positive candidates; observed positives are exempt.
- Total: PPO-clip + positive NLL anchor + GA. No KL regularization.

**Model and data.** The decoder-only generator has 0.5B parameters (8 layers, hidden size 1,536, 24 heads, 12 KV heads), pretrained on Meituan Local-Life data. Training data are eight days of hotel list-page traffic: seven days for training (~15M requests after down-sampling) and day eight for testing (~200k requests, split into click and order subsets). Curriculum training ran on 16 A100s; BGPO on 32 A100s. Evaluation uses beam width 100, the same as online.

**Serving.** An in-house SLM inference engine with FP8 and a fixed execution graph: prefill, beam selection and state updates compiled into one node run by a C++ runtime. Beams share prompt KV states. On an L40 it reaches 41.71% MFU vs. 6.82% for SGLang, with average/P90 latency of 11/14 ms at 10 QPS and 19/33 ms at 60 QPS (SGLang: 45/60 and 100/165 ms). MT-STAR is the primary recall channel, alongside a small supplementary channel. The combined candidates **bypass pre-ranking** and go straight to final ranking. The paper says this frees latency budget for a wider beam while end-to-end latency stays nearly unchanged.

## 3. Impact — potential & realized

**Offline (query-macro metrics, test day):**

| Method | Click R@30 | Click R@100 | Click NDCG@30 | Order R@30 | Order R@100 | Order NDCG@30 |
|---|---|---|---|---|---|---|
| DSSM (EBR) | 61.31% | 74.12% | 35.32% | 64.96% | 69.21% | 44.35% |
| TIGER | 73.87% | 86.36% | 47.07% | 85.93% | 92.13% | 55.92% |
| GeoGR | 75.01% | 87.49% | 48.57% | 86.67% | 93.42% | 56.39% |
| MT-STAR | 76.42% | 89.02% | 49.90% | 88.21% | 95.82% | 57.83% |

GNPR-SID sits between TIGER and MT-STAR on all six metrics.

- **Ablation (cumulative, Order R@30 / Order NDCG@30 / Click R@30):** vanilla GR 85.93/55.92/73.87 → +CoGeo-SID 87.35/56.36/75.79 → +curriculum 88.15/56.67/76.44 → +BGPO 88.21/57.83/76.42. CoGeo-SID gives the largest recall gain. BGPO mainly lifts Order NDCG@30 "with little change in recall", which the authors read as ranking relevant POIs higher.
- **SID prefix structure:** cluster spatial dispersion 2.44 km, collaborative neighbour retention (CNR@5) 19.26%. Without the collaborative contrast, the radius shrinks to 2.06 km but CNR@5 drops to 13.71%. Without geo alignment, CNR@5 is 20.13% but the radius more than doubles to 5.29 km.
- **Token alignment uses location:** mean distance from target to nearest top-30 candidate is 2.16 km with alignment vs. 4.36 km without. When location tokens are swapped for another same-city cell, the gap narrows to 0.29 km (5.93 vs. 6.22).
- **GA vs. post-hoc filter:** FarRatio@30 is 2.57% with GA vs. 6.43% without. A tuned distance filter matched the rate (2.55%) with slightly lower Order R@30 (88.13% vs. 88.21% with GA).

**Online A/B:** UV_CTCVR (the primary metric) +0.26%, order count +1.74%, both p<0.05. MT-STAR candidates account for over 90% of exposures and over 97% of orders in the first five list positions. The paper says it serves tens of millions of users.

**Potential (authors' future work):** process reward models inside BGPO, and unified objectives for relevance, accessibility and coverage.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A well-integrated geo-aware SID stack; each piece has close precedents, the GA-vs-filter comparison is the useful bit

Geo-aware codebooks, collaborative regularisation of RQ-VAE, staged token adaptation and beam-sourced PPO candidates all appear in the cited literature (OneLoc, GeoGR, PinGER, HiGR, LocalSUG and others). The contribution is joining them for one product and showing which part does what. The ablation answers that clearly: the tokenizer drives recall, and preference optimization mostly reorders.

For data scientists, two evaluation details are worth copying. First, the location-token swap test is a cheap counterfactual probe: if the model really uses context, swapping the context should hurt. Here the alignment benefit almost vanishes after the swap. Second, GA is compared with a post-hoc filter **tuned to the same FarRatio**. That matched-operating-point comparison is the honest way to evaluate a constraint built into training, and the honest answer is that the gain is small (0.08 pp of recall).

Caveats. The online lift (+0.26% UV_CTCVR) is small in relative terms; no confidence interval, traffic share or duration is given. The A/B also changes more than the retriever: pre-ranking is bypassed and the beam widened, so the online effect cannot be attributed to CoGeo-SID or BGPO alone. The "90% of exposures" share is partly mechanical when MT-STAR is the primary recall channel. Offline evaluation uses a single next-day test split, with no repeated splits or variance. The out-of-range range R_x is built from observed positives, which ties "accessibility" to past behaviour.

### Similar / related work

- [**Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation**](2026-11-18-arxiv-better-rankers-worse-retrievers-rl-generative-recommendation.md) (in this bank). Finds that GRPO-style RL on SID recommenders lifts top-of-list hits but lowers deep recall. MT-STAR's BGPO shows the same pattern of an NDCG gain with flat recall, and it includes a positive NLL anchor and missed-positive injection, which work against that loss.
- [**Don't Rewrite the SID Map: Topology Preservation for Generative Retrieval in Dynamic E-Commerce Search**](2026-10-20-arxiv-sid-topology-preservation-generative-retrieval-tmall.md) (in this bank). Another paper on what SID prefixes must preserve; MT-STAR measures prefix quality directly with spatial dispersion and neighbour retention.
- [**Generative Search and Recommendation at Shopify**](2026-11-12-shopify-sid-llm-generative-search-recommendation.md) (in this bank). An industrial SID-LLM deployment for comparison: e-commerce rather than location-anchored retrieval.
- [**OneLoc: Geo-Aware Generative Recommender Systems for Local Life Service**](https://arxiv.org/abs/2508.14646). Wei et al. A geo-aware generative recommender for local life service; cited as prior work on geography in generator training and rewards.
- [**GeoGR: Enabling Spatio-Temporal Aware Industrial-scale Generative POI Recommendations**](https://arxiv.org/abs/2602.10411). The strongest GR baseline in the offline table: learns POI representations from geographically constrained co-visits.

### Jargon buster

- **Semantic ID (SID)** — a short sequence of discrete codes standing for an item; similar items share leading codes, so a model can "generate" items token by token.
- **RQ-VAE** — residual-quantized autoencoder: each level quantizes what the previous level left over, giving coarse-to-fine codes.
- **Beam search** — keep the top-B partial sequences at each decoding step; an item whose prefix scores poorly early can be dropped before it is fully scored.
- **PPO-clip** — a reinforcement-learning update that limits how far the policy can move per step by clipping the probability ratio.
- **Unlikelihood loss** — a term that lowers the probability of specific unwanted outputs (here, out-of-range POIs).
- **FarRatio@30** — share of the top-30 candidates that fall outside the request's estimated geographic range.
- **UV_CTCVR** — share of unique visitors who complete a transaction; Meituan's primary online metric here.
- **MFU** — model FLOPs utilization: how much of the GPU's theoretical compute the model actually uses.
