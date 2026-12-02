---
id: arxiv-scenario-value-aware-model-scaling-ad-ranking
title: "Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic"
source: "Tencent (arXiv cs.IR)"
url: "https://arxiv.org/abs/2612.00834"
published: "2026-12"
added: "2026-12-02"
category: personalization-recsys
tags: [ads-ranking, scaling-laws, multi-scenario, token-mixing, compute-allocation, cvr-prediction, effective-rank, a-b-testing, tencent]
novelty: 3
sourced_via: "full-text fetch"
---

# Scenario- and Value-Aware Model Scaling for Ad Ranking on Heterogeneous Traffic

**Source:** [Tencent (arXiv cs.IR)](https://arxiv.org/abs/2612.00834) · Published 2026-12 · Added 2026-12-02
**Category:** Personalization & Recommender Systems · **Tags:** `ads-ranking`, `scaling-laws`, `multi-scenario`, `token-mixing`, `compute-allocation`, `cvr-prediction`, `effective-rank`, `a-b-testing`, `tencent`

## TL;DR

Che, Sun et al. at Tencent Ads present **Moira**, which scales a CVR ranking model without paying for the bigger model on every request. A 100M-parameter "full" branch serves ad slots carrying the top 20% of requests by historical revenue per request; a jointly trained 35M "lite" branch serves the other 80%. Both run on a new scenario-aware token-mixing backbone, **MoMixer**. The model has 16.7× the production baseline's parameters, yet total serving resources rise by only 11.7% (serving everything with the full branch would need +118.2%). A 12-day online A/B test shows **+1.96% overall GMV**: +2.64% on high-value traffic and +0.64% on low-value traffic.

## 1. Business context

One ranking model at Tencent serves more than ten thousand ad slots: combinations of platform (mobile, TV), scenario (immersive feed, interruptive splash) and media app (news, music). Value is heavily skewed: slots serving the top 20% of requests account for over 80% of revenue. The authors name two failures of uniform dense scaling (RankMixer-style):

- **Cost escalation.** Inference cost grows with request volume while the extra revenue lands in a few slots, so return on investment is poor. They formalise ROI as Σ R_s·Δr_s / Σ C_s·Δc_s over slots s.
- **Diminishing returns.** Scenario signals are treated as ordinary features with no dedicated pathway, so they get diluted as the model grows.

Why a data scientist should care: this treats model scaling as a budget-allocation decision measured per ad slot. It also reports a tiered A/B readout, which is the kind of evidence needed to defend spending on compute.

## 2. Technical details

**Value-tiered online routing**
- **Slot value** v_s = R_s / Q_s, revenue per request over the past n = 30 days. Slots are ranked by v_s. Those covering the top p = 20% of requests are labelled high-value (over 80% of revenue), and p can be adjusted as the budget changes. Labels are refreshed daily and synced to the routing service.
- **Joint training.** The full and lite branches sit in one computation graph and share one embedding table. Both are trained on *all* samples, because training each branch on its own tier would cause sample-selection bias and distribution shift when a slot changes tier. The lite branch has a smaller token dimension or fewer tokens.
- **Serving.** The two branches are exported as separate inference graphs on separate clusters that share one embedding service. Each request is routed by its slot's label.

**MoMixer backbone** (stacked blocks: token mixing, then a per-token FFN)
- **Scenario-Aware Tokenization:** a gate δ = 2.0·Sigmoid(ReLU(e_g W1) W2), computed from k scenario features (scenario ID, ad-slot ID, in-scenario behaviours) through a separate embedding table, rescales all feature embeddings element-wise. The result is split into T tokens.
- **Sparse Token Mixing** (inspired by SSR): each new token is D_m elements sampled at fixed random indices, drawn once at initialisation, from the concatenation of all tokens. This spreads out strong features so their gradients do not swamp low-coverage scenario features, at no extra cost.
- **Scenario-Aware Token Prefix:** each token gets a D_p-dim prefix sampled from a third, dedicated scenario embedding. D_p + D_m = D, so per-token FFN size is unchanged.

**Setup.** Training data is Tencent Ads "PCAD" logs (Tencent News, Tencent Video, QQ, and others) from May 2025 to September 2026: hundreds of millions of samples per day, more than 1,000 features, and a chronological train/validation/test split. Training is multi-task CVR (activation, booking, order, and more) in TensorFlow, with two blocks, FTML for dense and FTRL for sparse parameters. Baselines are the production PNN & MLP (6M dense parameters, 12M FLOPs), RankMixer and RankUp.

## 3. Impact — potential & realized

**Measured offline (relative ΔAUC vs. the PNN & MLP baseline, Activation / Booking / Order)**
- RankMixer-55M: +0.36 / +0.57 / +0.17%. RankUp-58M: +0.36 / +0.58 / +0.17%.
- MoMixer-58M (same 137M FLOPs as RankUp): +0.39 / +0.62 / +0.21%, i.e. 0.03–0.05% over RankMixer. GAUC on Order is +0.79% vs. +0.56% for RankMixer.
- MoMixer-100M (225M FLOPs): +0.44 / +0.67 / +0.26%. GAUC on Order: +1.00%.
- **Ablations (ΔAUC):** removing Sparse Token Mixing costs the most and most consistently (−0.025 to −0.028%). Removing the prefix costs −0.025% on Order. Removing scenario tokenization has little effect on Activation (−0.002%).
- **Embedding sharing:** stopping the lite branch's gradients into the shared embeddings costs the lite branch −0.10% AUC. Separate embedding tables match joint updates in accuracy but need +89% embedding storage.
- **Scaling:** AUC grows roughly log-linearly with parameters. Adding tokens (T) helps more below about 100M parameters, and widening tokens (D) helps more above that. The deployed full branch uses T = 48, D = 384.
- **Effective rank** across 48 tokens: MoMixer has a higher mean and a smaller standard deviation (13.4, vs. 25.7 for RankMixer and 20.4 for RankUp).

**Measured online**
- **Serving cost:** with FP16 inference (the baseline ran FP32), per-instance QPS changes by −54.18% for the full branch (225M FLOPs) and +17.50% for the lite branch (71M FLOPs). With a 20/80 split, required servers are 1.117× baseline (+11.7%), versus 2.182× if the full branch served all traffic. The authors call this a 10× reduction in incremental cost, with P99 latency within SLAs.
- **12-day A/B test:** overall ΔAUC is +0.55 / +0.51 / +0.27% and **ΔGMV is +1.96%**. High-value traffic: AUC +0.73 / +0.70 / +0.38%, **GMV +2.64%**. Low-value traffic: AUC +0.40 / +0.39 / +0.21%, **GMV +0.64%**. The overall figure is described as diluted because it includes guaranteed-delivery contract ads, which are not tiered. Moira is fully deployed in production.

**Potential.** The authors plan to replace static slot tiers with dynamic tiering based on incremental value. The same pattern of shared embeddings, two capacity tiers and routing by value looks portable to any ranker whose traffic value is skewed.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A sensible ROI framing of model scaling, with clean production numbers

Neither half is new on its own. Allocating compute by value goes back to DCAF and difficulty-aware pre-ranking, and scenario gating echoes PEPNet. Sparse mixing is borrowed from SSR. The useful contributions are coarse, slot-level static tiering, chosen on purpose to avoid the scheduling overhead of per-request routing, and the server-count arithmetic (Eq. 8) that makes the cost case clear.

For data scientists, the caveats are about measurement:
- The A/B test compares the whole package with the old 6M model. There is no uniform-100M arm, so the GMV given up on low-value traffic by routing is not measured.
- No confidence intervals or traffic split are reported.
- Part of the cost saving comes from FP16 inference rather than from routing.
- Offline AUC gains between architectures are a few hundredths of a percent.

Teams running multi-surface ad stacks are likely to adopt the tiered-serving pattern before the MoMixer details.

### Similar / related work

- [**Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models**](2026-11-20-meta-cost-aware-agentic-feature-optimization-fleet-ranking.md) (in this bank). Also treats ads-ranking capacity as a budgeted ROI problem, through feature selection rather than routing.
- [**Exploiting Feature-invariant Scaling Laws for Efficient A/B Experimentation in Recommendation Systems**](2026-11-11-meta-feature-invariant-scaling-laws-ab-experimentation-recsys.md) (in this bank). Uses recsys scaling curves to decide model changes; complements Moira's log-linear AUC-vs-parameters finding.
- [**RankUp: Towards high-rank representations for large scale advertising recommender systems**](https://arxiv.org/abs/2604.17878). The effective-rank baseline that MoMixer is compared against. RankMixer (Zhu et al., CIKM 2025) is the token-mixing backbone MoMixer builds on.

### Jargon buster

- **Token mixing** — instead of attention, features are grouped into tokens whose elements are reshuffled across tokens, then each token passes through its own FFN. It is cheap and GPU-friendly.
- **GAUC** — group AUC: AUC computed within each group (here, each ad) and then averaged, so it reflects ranking quality inside groups.
- **Effective rank** — exp(entropy of the normalised singular values) of a representation matrix. Low values signal representation collapse.
- **Value tiering** — labelling ad slots high- or low-value by historical revenue per request and serving each tier with a different-sized model.
- **Guaranteed delivery (GD)** — contract ads with pre-sold impression volumes. They are outside value tiering here.
- **MFU** — model FLOPs utilisation, the share of peak hardware throughput actually used.
