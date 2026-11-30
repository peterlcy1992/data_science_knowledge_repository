---
id: arxiv-two-stage-randomization-learned-balancing-score
title: "Two-Stage Randomization with a Learned Balancing Score: Efficiency and Robust Inference"
source: "Zhang et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.36996"
published: "2026-11"
added: "2026-11-30"
category: experimentation-causal
tags: [covariate-adaptive-randomization, biased-coin-design, two-stage-design, difference-in-means, semiparametric-efficiency, tabular-foundation-models, tabpfn, clinical-trials]
novelty: 3
sourced_via: "full-text fetch"
---

# Two-Stage Randomization with a Learned Balancing Score: Efficiency and Robust Inference

**Source:** [Zhang et al. (arXiv stat.ME)](https://arxiv.org/abs/2611.36996) · Published 2026-11 · Added 2026-11-30
**Category:** Experimentation & Causal Inference · **Tags:** `covariate-adaptive-randomization`, `biased-coin-design`, `two-stage-design`, `difference-in-means`, `semiparametric-efficiency`, `tabular-foundation-models`, `tabpfn`, `clinical-trials`

## TL;DR

Zhang, Ma and Xin (Renmin University; MD Anderson) propose a two-stage design. A simple-randomized pilot is used to learn ACCEPO, the average of the two centered outcome regressions. The second stage then runs Efron's biased coin to balance that learned score. If the learner is L²-consistent, the plain difference-in-means attains the oracle variance, which has the form of Hahn's (1998) efficiency bound. Without consistency, they derive the variance penalty and give a closed-form estimator that keeps confidence intervals valid. That second result is what licenses tabular foundation models (TabPFN 3.5, TabICLv2, CausalPFN) as learners. Simulated coverage stays near 95%, and the designs beat simple and moment-balancing randomization in nonlinear settings.

## 1. Business context

Covariate-adaptive randomization (CAR) is widely used in clinical trials to make arms comparable and estimates more precise. For continuous covariates, standard procedures minimize the imbalance of a prespecified set of features (means, second moments). Ma et al. (2024) showed that within a broad CAR family, the only design-reducible variance term comes from imbalance in one scalar function, m(X), the ACCEPO. If that imbalance is o_p(√n), the naïve difference-in-means reaches the optimal variance "by design", with no ex post regression adjustment. That keeps the analysis simple and transparent.

Two problems block this in practice:
- **m(X) is unknown.** It may be nonlinear, with interactions that fixed feature maps miss.
- **Modern learners lack guarantees.** Strong ones such as prior-data fitted networks (PFNs) have no established L² consistency guarantee, especially with fixed pretrained weights. Theory that assumes consistent learning would not cover them.

The paper asks whether valid inference is still possible when m(X) must be learned, and even when the learning need not converge.

## 2. Technical details

**Setup and target.**
- Potential outcomes with conditional means μ_a(X). The centered versions are m_a = μ_a − E[Y(a)], and ACCEPO is m = (m₁ + m₀)/2.
- Proposition 2.1 (restating Ma et al. 2024): under CAR, the difference-in-means variance is σ² = 2Var(ε₁) + 2Var(ε₀) + Var(m₁ − m₀) + 4σ_m². Only σ_m², the limiting variance of the normalized ACCEPO imbalance, depends on the design.
- If σ_m = 0, the variance equals the oracle V*. This has the form of Hahn's (1998) semiparametric efficiency bound with equal allocation.

**Procedure.**
- **Stage 1:** n₀ units, independent 1:1 randomization. Fit μ̂_{n₀,a} for each arm. Center each fit at its stage-1 arm mean and average the two to get the learned score m̂_{n₀}.
- **Stage 2:** n units, with m̂ held fixed. Each arriving unit gets the arm that reduces |Σ(2Tᵢ−1)m̂(Xᵢ)| with probability ρ ∈ (0.5, 1), Efron's biased coin. Ties are 0.5.
- **Estimator:** difference-in-means on stage-2 data only (the "unpooled" estimator).

**Theory with consistent learning.**
- **Theorem 4.1:** the learned-score imbalance is o_p(√n) without assuming consistency. With L² consistency (Assumption 3), the true ACCEPO imbalance is also o_p(√n).
- **Assumption 4** is a "nonvanishing" condition so the score does not collapse to zero. The authors call it weaker than the spread-out condition of Ma et al.
- **Theorem 4.2:** √n(τ̂ − τ) → N(0, V*) along any sample-size sequences. The proof uses a conditional Lindeberg–Feller CLT for triangular arrays, so it imposes no growth-rate restriction. For example, n₀ = log n gives √N(τ̂ − τ) → N(0, V*), meaning no first-order efficiency loss from discarding a vanishing pilot.
- **Theorem 4.3:** a plug-in variance estimator built from the fitted μ̂ is consistent.

**Theory without consistent learning (Section 4.2).**
- Define a scaling coefficient d = E[m · sgn(m̂) | D]/E[|m̂| | D]. Under the biased coin this yields a martingale representation.
- **Theorem 4.4:** τ̂ is consistent and asymptotically normal with variance V_{n₀} = V* + 4E[(m − d·m̂)² | D]. The penalty is four times the conditional mean-squared gap between ACCEPO and a rescaled learned score.
- **Theorem 4.5:** a closed-form estimator V̂_{n₀,n} (equation 5) built only from arm-centered outcomes, sgn(m̂) and |m̂| is consistent for it. This addresses the variance-estimation difficulty flagged in Ma et al. (2024, Remark 4.4).
- **Remark 4.4:** both results hold even when the pilot size n₀ is fixed, although a poorly learned score may hurt efficiency.
- **Appendix A.1:** for PFNs, a pseudo-target is defined by averaging predictions over pilot datasets. Under a replacement-stability condition (via Efron–Stein), the learned score concentrates around it. The authors state that this condition "has not been verified here for the pretrained PFNs used in our simulations."

**Extensions.**
- **Pooled estimator (Theorem 5.1):** an inverse-variance combination of a stage-1 ATE estimator (fully interacted OLS in the simulations) with the stage-2 estimator. It strictly improves first-order precision when the pilot share λ ∈ (0, 1).
- **Multi-stage design (Theorem 5.2):** split stage 2 into K stages, re-learn the score from accumulated data, and reset imbalance each stage. It reaches the same V*.

**PFN implementation.**
- TabPFN 3.5 and TabICLv2 use *disjoint* encoding: one model instance per arm, with that arm's pilot data as context.
- CausalPFN takes the full pilot sample as shared context and is queried at a = 0 and a = 1.
- Pretrained weights stay fixed in every case.

**Remark 3.1 vs PROCOVA.** PROCOVA learns a control-only prognostic score from historical controls and adjusts at analysis. Its optimality assumes a constant treatment effect. This design learns from both arms and balances at the design stage without that restriction.

## 3. Impact — potential & realized

**Measured — simulations.**
- Setup: five data-generating models with ATE = 2.0. Scenario 1 is linear and additive; Scenarios 2–5 are nonlinear, with heterogeneity, interactions, nuisance covariates and (Scenario 5) heteroscedasticity.
- N ∈ {1,000, 2,000, 5,000}, λ ∈ {0.10, 0.15, 0.20}, 1,000 replications, ρ = 0.9.
- Comparators: simple randomization (SR), COV(1,1,0) and COV(1,p,1) (balancing first and second covariate moments), the three PFN designs, and an oracle ACCEPO_True.

Results:
- **Imbalance (Table 1, λ = 0.15).** Learned-score imbalance shrinks toward zero. True ACCEPO imbalance also falls, but a gap to the oracle remains. In Scenario 3 at N = 5,000, n^{-1/2}|imbalance| is 3.019 under SR and 0.898 under COV(1,p,1). The PFN designs get 0.399 (TabPFN), 0.646 (TabICL) and 0.724 (CausalPFN). The oracle gets 0.051. COV(1,1,0) wins in the linear Scenario 1, as expected.
- **Precision (Table 2).** All means are about 2.00. Scenario 3, N = 5,000: SD 0.135 (SR), 0.114 (COV(1,1,0)), 0.071 (COV(1,p,1)), 0.063 (TabPFN), 0.061 (oracle). The PFN designs beat both COV designs in the nonlinear scenarios at larger N.
- **Coverage (Table 3).** CIs from the Section 4.2 estimator cover between 93.1% and 96.5% across all PFN, N and λ cells. The Section 4.1 plug-in estimator also covers close to nominal, with "slightly larger" deviations (Table B.5).
- **Pooling (Table B.6, N = 2,000).** Variance reductions are all positive, ranging from 2.3% to 19.8%.
- **Multi-stage (Table B.7, N = 5,000, λ = 0.10, K = 9).** Imbalance is lower, e.g. Scenario 3 TabPFN 0.523 → 0.334, with SD 0.063 → 0.061. Runtime rises several-fold, e.g. TabPFN from 4.51 s to 28.19 s per replication in Scenario 3.
- **vs PROCOVA (Table B.8, N = 1,000, λ = 0.2).** Variances are comparable in Scenarios 1–2 and lower for ACCEPO designs in 3–5. Scenario 5: 10.03e-3 (ACCEPO_TabPFN) vs 12.19e-3 (PROCOVA_TabPFN).

**Measured — semi-synthetic clinical trials.** Outcomes are simulated from arm-specific BART fits plus Gaussian noise, and patients are re-randomized under each design (1,000 replications).
- **ACTG 175** (N = 1,054; week-20 CD4 count; ATE 72.17): at λ = 0.15, SD 8.04 (SR) vs 5.80–5.99 (PFN) vs 5.71 (oracle).
- **AWARE** (N = 3,414; 16 covariates; 6-month risky-behaviour count; ATE −3.31): at λ = 0.15, SD 0.80 (SR) vs 0.56–0.58 (PFN) vs 0.56 (oracle).
- The PFN designs "generally improve" on moment balancing. Against COV(1,1,0) the gain is modest, e.g. 6.31 vs 5.80 on ACTG at λ = 0.15.

**Limitations and future work (stated).**
- Two arms, the ATE, and the same population in both stages.
- Future directions: multiple treatments and general allocation functions, transportability when populations or outcome mechanisms change between stages, and multiple endpoints and other estimands.
- The PFN replacement-stability condition is unverified.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A tidy "learn the right thing to balance, then prove inference survives a bad learner" result

The building blocks are known: the ACCEPO target and CAR theory (Ma et al. 2024), Efron's biased coin, pilot-then-adapt designs (Hahn, Hirano & Karlan 2011; Tabord-Meehan 2023), and prognostic-score balancing. The genuinely useful contribution is Section 4.2. A learner that does not converge gives up efficiency, not validity, and there is a simple closed-form variance that prices the gap. I think this framing will be copied: it is what lets practitioners use black-box tabular foundation models at the design stage without a consistency proof. The oracle-efficiency result is less surprising. It is the design-stage twin of nonparametric covariate adjustment. Note that the PFN-specific theory (pseudo-target, replacement stability) is conditional on an assumption the authors say they have not verified.

For online experimentation, this is my extrapolation; the paper is about clinical trials. Two points matter:
- **Fit.** Most A/B platforms randomize by hash, and CUPED or ML-based regression adjustment gets similar efficiency after the fact. So the design applies mainly where units arrive sequentially, samples are small and expensive, and the analysis must stay a pre-registered difference-in-means: B2B pilots, sales-team experiments, marketplace supply-side tests.
- **Gains.** The improvement over plain mean-balancing is modest in the semi-synthetic trials, and it is largest when outcome surfaces are nonlinear.

Operational costs are real: a pilot share of 10–30%, model calls at assignment time, and the multi-stage variant's roughly 3–6× runtime.

### Similar / related work

- [**Covariate-adaptive randomization using historical data and bootstrap-based inference**](2026-10-20-arxiv-covariate-adaptive-randomization-historical-data.md) (in this bank) — also balances a learned prognostic score, but learns it from external historical data and uses a design-mirroring bootstrap rather than a closed-form variance.
- [**Looking Forward to Constructing Better Causal Comparisons**](2026-11-12-arxiv-looking-forward-better-causal-comparisons-prognostic-scores.md) (in this bank) — uses TabPFN 3.5 prognostic scores to pick control units in observational designs; same "foundation model as nuisance learner" idea, different stage.
- [**Stratified Randomization Incorporating Historical Control Data**](2026-11-17-arxiv-stratified-randomization-historical-control-data.md) (in this bank) — another allocation-stage use of prior data, by over-allocating to treatment within strata.
- [**Efficient Semiparametric Estimation of Average Treatment Effects Under Covariate Adaptive Randomization**](https://arxiv.org/abs/2305.08340) — Rafi (2023), the ex post nonparametric-adjustment route to the same efficiency bound.
- [**Inference under covariate-adaptive randomization with many strata**](https://arxiv.org/abs/2405.18856) — Xin, Liu & Ma (2024), source of the conditional triangular-array CLT argument reused here.
- **Increasing the Efficiency of Randomized Trial Estimates via Linear Adjustment for a Prognostic Score (PROCOVA)** — Schuler et al. (2022). Historical control-only prognostic score used at analysis; the paper's simulation comparator.

### Jargon buster

- **ACCEPO** — the average of the treated and control conditional mean functions, each centered at its own mean. It is the one covariate summary whose imbalance inflates the difference-in-means variance.
- **Covariate-adaptive randomization (CAR)** — assignment probabilities depend on how balanced the arms currently are on chosen covariate features.
- **Efron's biased coin** — assign the arm that improves balance with probability ρ > 0.5 (here 0.9) instead of deterministically, so assignments stay unpredictable.
- **Oracle variance / semiparametric efficiency bound** — the smallest asymptotic variance any regular ATE estimator can reach; here it is reached by a plain difference in means.
- **L² consistency** — the learned function's mean-squared distance from the true function goes to zero as the pilot grows.
- **Prior-data fitted network (PFN)** — a transformer pretrained on synthetic datasets that predicts for a new dataset in one forward pass, using that data as context, without retraining (e.g. TabPFN, TabICL, CausalPFN).
- **Pooled estimator** — an inverse-variance weighted average of the pilot-stage and main-stage ATE estimates.
