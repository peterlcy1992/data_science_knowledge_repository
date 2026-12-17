---
id: arxiv-discordance-retrieval-sparse-llm-evaluation
title: "Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs"
source: "arXiv (cs.IR) — Li, Xie, Zhang et al. (Nanjing University, Shanghai AI Laboratory, Suzhou Laboratory)"
url: "https://arxiv.org/abs/2612.25779"
published: "2026-12"
added: "2026-12-17"
category: llm-genai
tags: [llm-evaluation, sparse-evaluation, efficient-benchmarking, difference-estimator, shrinkage, nearest-neighbours, model-selection, regret, open-llm-leaderboard, survey-sampling, ensembles]
novelty: 3
sourced_via: "full-text fetch"
---

# Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs

**Source:** [arXiv (cs.IR) — Li et al. (Nanjing U., Shanghai AI Lab, Suzhou Lab)](https://arxiv.org/abs/2612.25779) · Published 2026-12 · Added 2026-12-17
**Category:** LLMs & Generative AI · **Tags:** `llm-evaluation`, `sparse-evaluation`, `efficient-benchmarking`, `difference-estimator`, `shrinkage`, `nearest-neighbours`, `model-selection`, `regret`, `open-llm-leaderboard`, `survey-sampling`, `ensembles`

## TL;DR

"Sparse evaluation" estimates a new LLM's full benchmark score from a few answers, using leaderboard records of past models. The authors show that estimates which borrow the *scores* of similar past models can never exceed the best past model, so strong new models get underrated. Borrowing their *corrections* instead (full score minus score on the same few questions) removes that cap. This is a survey-sampling difference estimator. Their method, DiscoRD, blends the two with a trust weight learned on held-out models. Across 13 settings in four benchmark collections it has the lowest or second-lowest MAE in every one, and no baseline is significantly more accurate in any of them.

## 1. Business context

- **The cost.** Evaluating every new model and every training checkpoint on a full benchmark suite is expensive, and "the cost recurs".
- **Sparse evaluation.** Each new model (the *candidate*) answers a few *anchor* questions per benchmark. A method learned from past models' records maps those answers to an estimate of the full score.
- **The bias.** "An estimate learned from past models is pulled towards their level, and the strongest new models are pulled the most." This bias "persists as the new model answers more questions".
- **Why it matters for decisions.** The usual use case is picking the best model. Yet methods are usually compared by average error over all candidates. So "a method can do well on average and still pick poorly".
- **A hidden cost in ensembles.** Several published methods choose their own questions for each candidate. An ensemble of them makes the candidate answer the union of those questions, at a cost above the reported budget.

## 2. Technical details

**Setup.**
- A benchmark has N questions. Model m scores r_mq ∈ [0, 1] on question q.
- True score y_m is the mean over all N questions. Anchor mean g_m is the mean over the A anchor questions.
- An **evaluation memory** holds past models with answers to every question. Public leaderboards already keep these, so the memory "adds nothing to the cost". Cost is the number of distinct questions the candidate answers.

**Two ways to read the memory.** Take the k nearest past models N_k(c), with weights w_j(c) that sum to one.
- **Consensus retrieval:** ŷ_con = Σ w_j · y_j. Borrow the neighbours' scores.
- **Discordance retrieval:** ŷ_dis = g_c + Σ w_j · δ_j, where δ_j = y_j − g_j is each neighbour's local correction. Equivalently ŷ_dis = ŷ_con + Δ_c, where Δ_c = g_c − Σ w_j g_j is the *discordance*: how far the candidate's anchor mean lies above its neighbours'.
- Error of discordance retrieval = Σ w_j (δ_j − δ_c). It "depends only on how the neighbours' local corrections differ from the candidate's own".
- The paper notes that discordance retrieval "is such a difference estimator" from survey sampling, with the nearest past models as the prediction.

**DiscoRD (fusion with learned trust).**
- Several *consensus predictors* (SparseEval-MLP, a ridge regression across benchmarks, and consensus kNN under two distances) and two *discordance predictors* (discordance kNN under the same two distances).
- **Distances:** a *score distance* (Euclidean over standardised per-benchmark score profiles; the candidate's profile comes from SparseEval-MLP estimates) and a *response distance* (Euclidean over anchor answers; for binary answers, the square root of the number of disagreements). Neighbour weights are inverse-distance. Each predictor picks k from {1, 5, 10, 25, 50} by validation MAE.
- **Fusion:** weights α on the simplex, per benchmark, minimise validation MAE. Because each discordance predictor is a consensus prediction plus Δ, the fused estimate is a consensus estimate plus Σ α_d · Δ_d. The α_d are "the trust that DiscoRD places in discordance". Consensus-only methods are the special case α_d = 0.
- **Smoothing:** α' = (1 − λ)α + λ/K with λ = K / (K + |V|). A small validation set falls back to equal weights. "The rule needs no tuning."
- All predictors read the same anchor answers, so cost stays at A questions per benchmark. Fitting adds about **0.15 s per benchmark and run** on one CPU thread.
- A published method can be plugged in as the only consensus predictor (K = 3 with the two discordance predictors).

**Theory (proofs in the appendix).**

| Result | Statement (paraphrased) |
|---|---|
| Prop. 1 — memory ceiling | ŷ_con ≤ y_max (best past model) for any anchors, distance or weights. So error ≥ (y_c − y_max)₊ at every budget, "even at A = N where the anchor mean alone is exact". The bound is largest for the true champion. |
| Prop. 2 — discordance error | With anchors drawn uniformly without replacement and fixed weights, E|ŷ_dis − y_c| ≤ √((N−A)/((N−1)A)) · S_c, where S_c is the weighted SD of per-question answer differences to the neighbours. A matching lower bound (constant 1/32) shows no estimate from the same information beats this rate by more than a constant factor in the worst case. |
| Prop. 3 — optimal trust | For ŷ_con + βΔ, MSE = (1−β)²·mean(b²) + β²·mean(σ²). The best β* = b̄² / (b̄² + σ̄²) and the error at β* is (1 − β*) times consensus error. Trust rises with closer neighbours, more questions and more candidates above the ceiling. |
| Prop. 4 — selection | Regret of picking the top estimate ≤ error on the true champion + error on the picked model. These two errors weigh at most 2/n in MAE, so MAE and selection metrics can rank methods differently, more so as n grows. |

The authors frame consensus retrieval as a shrinkage estimate, which is "spread more tightly than the true values" (Louis 1984; Ghosh 1992).

**Data and protocol.**

| Setting | Benchmarks | Questions per benchmark | Memory | Validation | Candidates |
|---|---|---|---|---|---|
| OLLB-150 | 6 | 756–12,032 | 640 | 150 | 150 |
| OLLB-708 (later uploads) | 6 | 756–12,032 | 640 | 150 | 708 |
| OLLB-temporal (split 1 Apr 2024) | 6 | 817–14,042 | 2,585 | 300 | 630 |
| OLLB-4155 (memory scaling) | 6 | 817–14,042 | 4,155 | 300 | 300 |
| WILD (65 production models) | 24 | 541–13,869 | 33–56 | 7–15 | 1–17 |
| DataDecide (6,612 checkpoints) | 9 | 500–10,042 | 135–3,964 | 45 | 45 |
| AlpacaEval (judge-scored) | 1 | 790 | 130 | 44 | 44 |

- Splits keep a candidate's organisation (OLLB-150, OLLB-temporal, WILD) or data mix (DataDecide) out of the memory.
- 30 runs per setting: three seeds × ten anchor draws. Anchors follow SparseEval on OLLB and are uniform elsewhere.
- **12 baselines from seven papers**: anchor mean, AIPW, three tinyBenchmarks IRT variants, IRSL-CAT-1PL, Nested-MIRT-VOpt, SparseEval-MLP/Linear, mRMR+KRR, Random+KRR, BenchPress (matrix completion).
- **31 metrics in seven groups**: estimation error, whole ranking, order within top k, top-k recovery, NDCG, finding the best model (Hit@k, MRR) and regret@k.
- **Tests:** paired two-sided Wilcoxon signed-rank tests over cells, Holm-corrected within each metric and setting. Figure intervals are bootstrap 95%.

## 3. Impact — potential & realized

**Main MAE results (%, lower is better; Table 1).**

| Setting, A | Best baseline | DiscoRD |
|---|---|---|
| OLLB-150, 20 | 2.21 (Random+KRR) | **1.93** |
| OLLB-150, 100 | 1.39 (Random+KRR) | **1.30** |
| OLLB-708, 20 | 2.55 (Random+KRR) | **2.50** |
| OLLB-708, 100 | **1.65** (Random+KRR) | 1.73 |
| OLLB-temporal, 20 | 2.52 (Random+KRR) | **2.14** |
| OLLB-temporal, 100 | 1.49 (Random+KRR) | **1.41** |
| WILD, 10 | 6.90 (Random+KRR) | **5.20** |
| WILD, 20 | 5.38 (Random+KRR) | **4.38** |
| WILD, 50 | 3.72 (Random+KRR) | **3.37** |
| DataDecide, 20 | 2.91 (Random+KRR) | **2.87** |
| DataDecide, 100 | 1.66 (Random+KRR) | **1.60** |
| AlpacaEval, 20 | 3.76 (SparseEval-Linear) | **3.69** |
| AlpacaEval, 100 | **1.76** (SparseEval-Linear) | 1.77 |

- DiscoRD is lowest or second-lowest everywhere, and lowest in every setting that keeps candidates' organisations out of memory. "No baseline is significantly more accurate than DiscoRD in any setting."
- The biggest gains are on WILD, where the memory is small (33–56 models) and candidates include closed frontier systems.

**Selection (Recall@10, %, higher is better).** DiscoRD's gains are largest where consensus methods struggle: OLLB-708 at A = 20 (31.9 vs. 24.8 best baseline) and WILD at A = 10 (65.5 vs. 55.0). It is not best everywhere: on DataDecide, Nested-MIRT-VOpt is higher (76.7 vs. 72.8 at A = 20; 86.2 vs. 84.4 at A = 100), and on OLLB-temporal at A = 100 IRSL-CAT-1PL is higher (65.0 vs. 62.9). Across all 31 metrics, DiscoRD "ranks first or second on every one", while the strongest baseline changes between groups.

**The memory ceiling on real runs (Table 3, medians in pp, candidates above the ceiling).**

| | OLLB | WILD | DataDecide |
|---|---|---|---|
| Gap from ceiling to true score | 1.26 | 1.19 | 0.84 |
| Shortfall below ceiling, Score-kNN (consensus) | 6.21 | 5.00 | 2.88 |
| Shortfall, Response-kNN (consensus) | 5.25 | 5.45 | 3.02 |
| Shortfall, Discordance Score-kNN | 0.22 | −1.56 | −0.62 |
| Shortfall, Discordance Response-kNN | 0.08 | 0.73 | 1.84 |

No consensus-retrieval estimate exceeded the ceiling in 535,680 (OLLB), 204,750 (WILD) and 145,800 (DataDecide) estimates per predictor. Negative shortfalls mean the median discordance estimate passed the ceiling.

**Ablations (Table 2, MAE %).**
- Building up from no memory on OLLB-150 at A = 20: anchor mean 11.56 → global correction 8.75 → stratified correction (16 strata) 2.76 → DiscoRD 1.93.
- Removing the discordance predictors raises error in every setting; the largest jump is WILD at A = 50 (3.37 → 4.41). On OLLB it raises regret@1 more than MAE.
- Equal fusion weights (e.g., 2.47 on OLLB-150, A = 20) and the best single predictor (2.17) are both worse.
- Gains come "mainly from what the memory holds" (closer neighbours), not from predictor design. Choosing neighbours carries almost all of the kNN gain; weighting them adds little.

**Other findings.**
- **Transfer:** fusing the two discordance predictors with five published methods helps the weaker ones more; "the two strongest keep their accuracy".
- **Rulers disagree:** ranked by MAE vs. regret@1, most methods move by five places or more. Regret@1 and top-20 Spearman cluster away from MAE, and MAE drifts further from regret@1 as candidates grow.
- **Ensemble cost:** an ensemble of self-selecting methods asks each candidate **3.3 to 4.9 times** the reported budget. At the same reported budget the ensemble is more accurate, but at matched questions it is less accurate in every ecosystem and selects worse on WILD and OLLB.
- **Predictable gains:** discordance helps more for candidates with closer neighbours and on benchmarks where candidates spread more widely. Spread estimated from anchor answers predicts the gain about as well as the true spread, often from a single run.

**Limitations the authors state.** It needs a memory evaluated under the same protocol; a new or private benchmark, or a changed prompt format, first needs full evaluations. A model far beyond the memory gets an estimate resting mainly on its own few answers. Only English, fixed-question benchmarks were tested. For high-stakes choices they suggest evaluating the top few candidates in full.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a classic survey-sampling idea applied cleanly to LLM evals, with a sharp diagnosis of why current methods underrate frontier models

**What is genuinely useful.** Proposition 1 is almost trivial — a weighted average cannot exceed its largest input — but naming it matters. It explains a failure that matters most at exactly the decision point: the top of the leaderboard. Table 3 shows it is not academic: consensus kNN falls 2.9–6.2 pp below the ceiling for the very models you most want to find.

**What is not new.** The difference estimator, and its modern form in prediction-powered inference, are well known; the authors say so. The trust weight β* is the usual bias-variance blend. The novelty is the *local* control variate: using nearest past models as the prediction, and showing every consensus method can be lifted by adding βΔ.

**The evaluation-design lessons travel further than the method.**
- **Estimation vs. selection metrics.** Proposition 4 is a tidy argument for why MAE is the wrong scorecard if the job is "pick the best model". Product teams evaluating rankers or prompts face the same trap.
- **Hidden budget in ensembles.** Counting the union of questions is basic cost accounting, but the 3.3–4.9× figure is a useful warning when reading efficient-benchmarking papers.
- **Statistical hygiene.** 30 runs, held-out organisations, paired Wilcoxon with Holm correction and 31 metrics is more careful than most papers in this area.

**Caveats.** Margins at higher budgets are small (e.g., 1.41 vs. 1.49 MAE). Selection gains are mixed on DataDecide. The method gives point estimates without intervals; a PPI-style confidence interval around the discordance estimator would be the natural next step and fits its unbiasedness under random anchors. Ranking by MAE vs. Recall@10 also depends on which settings you look at, a point the paper itself makes.

**Who will use it.** Labs and platform teams who evaluate many checkpoints against a stable internal suite. It is cheap (CPU, ~0.15 s), and code is public.

### Similar / related work

- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — the other side of top-of-leaderboard bias: sorting noisy scores overstates the winner, while consensus sparse estimates understate strong newcomers.
- [**The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs**](2026-12-15-arxiv-correlation-mirage-benchmark-tail-dependence.md) (in this bank) — also on the Open LLM Leaderboard; whole-population statistics mislead about the top models.
- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — using earlier results to plan eval budgets; complementary sampling-design view.
- [**Prediction-Powered LLM Ranking with Adaptively Collected Human Feedback**](2026-11-11-arxiv-pp-rank-prediction-powered-llm-ranking-adaptive-feedback.md) (in this bank) — prediction-powered correction for ranking LLMs, the same difference-estimator family.
- [**When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection**](2026-12-01-arxiv-winners-curse-protects-llm-update-audits.md) (in this bank) — selection effects when choosing among checkpoints.
- [**tinyBenchmarks: evaluating LLMs with fewer examples**](https://arxiv.org/abs/2402.14992) — Maia Polo et al. (2024); IRT-based sparse evaluation and three of the baselines.
- [**PPI++: Efficient Prediction-Powered Inference**](https://arxiv.org/abs/2311.01453) — Angelopoulos, Duchi & Zrnic; the modern inference framework for difference-style estimators.
- [**Efficient benchmarking is just feature selection and multiple regression**](https://arxiv.org/abs/2605.25773) — Bowyer et al. (2026); source of the mRMR+KRR and Random+KRR baselines.
- [**You don't need to run every eval**](https://arxiv.org/abs/2606.24020) — Zeng & Papailiopoulos (2026); source of the BenchPress matrix-completion baseline.
- [**Efficient evaluation of LLM performance with statistical guarantees**](https://arxiv.org/abs/2601.20251) — Wu, Nair & Candès (2026); cited related work on statistically valid efficient evaluation.
- **SparseEval (Zhang et al., ICLR 2026)** — the published estimator DiscoRD uses as a consensus predictor and whose anchor choice it follows on OLLB.

### Jargon buster

- **Sparse evaluation** — Estimating a model's full benchmark score from its answers to a small subset of questions.
- **Evaluation memory** — The stored per-question results of past models on the same benchmark, e.g., from a public leaderboard.
- **Consensus retrieval** — Estimating a new model's score as a weighted average of the scores of its most similar past models.
- **Discordance retrieval** — Taking the new model's own subset score and adding the average correction (full minus subset score) of its most similar past models.
- **Memory ceiling** — The best true score among past models; consensus estimates can never exceed it.
- **Difference estimator** — A survey-sampling estimator that predicts every unit and then corrects the total by the mean prediction error on a small labelled sample.
- **Regret@1** — How many points worse the model you picked is than the true best model.
- **Holm correction** — A step-down method that adjusts p-values when running many tests, controlling the chance of any false positive.
