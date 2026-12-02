---
id: arxiv-long-term-effects-separate-treatment-outcome-data
title: "Causal Inference for Long-Term Effects from Separate Treatment and Outcome Data"
source: "Liu et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.00715"
published: "2026-12"
added: "2026-12-02"
category: experimentation-causal
tags: [data-fusion, long-term-effects, surrogacy, instrumental-variables, mediation, direct-effect, multiply-robust, cross-fitting, influence-function]
novelty: 3
sourced_via: "full-text fetch"
---

# Causal Inference for Long-Term Effects from Separate Treatment and Outcome Data

**Source:** [Liu et al. (arXiv stat.ME)](https://arxiv.org/abs/2612.00715) · Published 2026-12 · Added 2026-12-02
**Category:** Experimentation & Causal Inference · **Tags:** `data-fusion`, `long-term-effects`, `surrogacy`, `instrumental-variables`, `mediation`, `direct-effect`, `multiply-robust`, `cross-fitting`, `influence-function`

## TL;DR

Suppose one dataset has treatment and a short-term outcome M, and another has M plus the long-term outcome Y, but neither has both treatment and Y. Surrogate-index methods link the two by assuming treatment has no effect on Y except through M. This paper drops that assumption. It instead requires an instrument Z for M in the long-term dataset, and identifies both the mediated (natural indirect) and direct effects of treatment on Y. The influence-function estimators are triply robust for the mediated effect and robust to five model combinations for the direct effect. In simulations with a true direct effect of 5, they stay near-unbiased with about 93–95% coverage, while the Athey et al. surrogate index covers only 38–40%.

## 1. Business context

Long-term metrics (retention, LTV, health outcomes, grades) often sit in a different system from the treatment record. An experiment log has assignment and early metrics. A follow-up or warehouse table has early metrics and the long-run outcome, but treatment is missing there because of separate collection systems, data-sharing limits or privacy rules. The standard bridge is the surrogate index (Athey, Chetty, Imbens and Kang), which needs Y to be independent of treatment given the surrogate and covariates. The authors call this assumption "restrictive", because treatments often act through several pathways. If it fails, the long-term estimate is biased. The bet here is that a variable which shifts the short-term outcome without directly affecting Y (an encouragement or offer, for example) can replace surrogacy, and that it is needed only in the long-term dataset.

## 2. Technical details

- **Data layout.** Auxiliary sample (R=1) observes (X, A, M). Target sample (R=0) observes (X, M, Y, Z). The estimands are θᴹ (natural indirect effect via M) and θᴰ (natural direct effect) in the target population. The ATE is θᴹ + θᴰ.
- **Mediated-effect assumptions.** A is exchangeable for M given X in the auxiliary sample. Z is a valid IV for M in the target sample. M's potential outcomes transport across samples (M⁽ᵃ⁾ ⊥ R | X). The structural model is Y = b(U,X) + δ(U,X)A + r(M,X) + ε, with no additive M–A or M–U interaction. Completeness and mediator overlap complete the list. The mediated-effect identification **allows unmeasured M–Y confounding**.
- **Two identification routes for θᴹ.** Theorem 1 solves an IV integral equation E(Y|Z,X,R=0) = E{r̃(M,X)|Z,X,R=0} for an outcome bridge r̃, then takes treated-minus-control contrasts of r̃ in the auxiliary sample. Theorem 2 uses a bridge weight ωᴹ(Z,X), estimated from a conditional moment equation built on the sampling score π(X) and propensity e(X), with θᴹ = E{ωᴹY | R=0}.
- **Direct effect (stronger assumptions).** The outcome may not depend on U, which rules out unmeasured A–Y and M–Y confounding. Cov(A,M|X,R=1) must be nonzero, and Cov(Y,M|X) must be equal across the two samples ("equi-covariance"). Theorem 3 is a covariance ratio: [Cov(Y,M|X,R=0) − Cov(r̃,M|X,R=1)] / Cov(A,M|X,R=1). Theorem 4 is a bridge-weight alternative.
- **Estimation.** The authors use influence-function-based estimators, not the efficient influence function. The θᴹ estimator is consistent and asymptotically normal if any one of three nuisance-model sets is correct (Theorem 6). The θᴰ estimator needs μ_ηA correct plus any one of five combinations (Theorem 9). A cross-fitted version, with folds formed separately within each sample, is √n-consistent when nuisance products converge at o(n^-1/2), for example all RMSE rates faster than n^-1/4 (Theorem 7). Variance comes from a sandwich estimator or the bootstrap.

## 3. Impact — potential & realized

**Measured (simulations, then one illustrative real-data analysis).**
- **Setup.** The data are synthetic, with true θᴹ = 10 and θᴰ = 5. Runs use n = 2,000/5,000/10,000, 500 replications, 200 bootstrap draws and five-fold cross-fitting. Values below are on the paper's ×100 scale.
- **Mediated effect, no unmeasured confounding.** At n=10,000 the proposed estimator has bias 0.01 and coverage of 93.4–94.2% when at least one robustness set is correct. With all models misspecified, bias is 0.24 and coverage 87.6%. The Theorem 1 and 2 plug-ins break when their own models are wrong (bias about 0.24–0.25). The Athey surrogate index has bias of about 0.82 and coverage of 37.8–40.2%.
- **Mediated effect with unmeasured M–Y confounding.** Bias is 0.01 and coverage 94.4–94.8%. Athey has bias of about 0.35 and coverage of 88.8–89.4%.
- **Direct effect.** Across the five robustness configurations, absolute bias is ≤0.03 and coverage 92.4–94.8%. Single-route plug-ins reach bias of −2.72 or −5.70 with 0.4% coverage under misspecification. With all models misspecified, the proposed estimator has bias −0.83 and coverage 58.8%. A surrogacy-based approach implicitly sets θᴰ = 0, so its bias is −5.
- **Project STAR (Canadian scholarship RCT).** The analysis uses 1,079 students after subsampling to make A and Z approximately independent, randomly split into 647 target and 432 auxiliary records. A is the merit-scholarship offer, Z the academic-support offer, M support sign-up and Y the fall-term grade. Estimated mediated effects: oracle full-data 0.119 (SE 0.141), Theorem 1 0.099, multiply robust 0.145 (SE 0.369), Theorem 2 1.161 (SE 1.024). None is significant. The surrogate index gives −0.136, with the opposite sign. The authors attribute this to the scholarship's direct effect on effort, which violates surrogacy. The split into two samples is artificial, made from one trial.

**Potential.** Teams can estimate long-term effects when treatment and outcome logs cannot be joined, without assuming the short-term metric captures everything. They also get a direct/indirect decomposition that shows how much of the effect a proxy metric misses.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A principled way out of the surrogacy assumption, with a demanding list of replacement assumptions

The genuinely new piece is moving the instrument from the treatment (two-sample IV) to the short-term outcome, and needing it in the long-term dataset only. That lets surrogacy fail and still recovers the mediated effect. The estimation machinery (bridge functions, multiply robust influence functions, cross-fitting) is standard modern semiparametrics. The price is high. You need a valid IV for the short-term metric, completeness and a no-interaction outcome model. The direct effect additionally needs no unmeasured A–Y or M–Y confounding and equal Y–M covariance across samples. Product experiments rarely have such an instrument for an engagement metric, though randomized encouragements (prompts, offers) could serve. The STAR example is honest but underpowered: every interval crosses zero, and the Theorem 2 estimate is unstable. In practice the most useful role may be as a diagnostic, flagging when a surrogate-index estimate is likely biased by a direct pathway.

### Similar / related work

- [**Causal Effect Estimation Under Uncertain Statistical Surrogacy**](2026-11-20-arxiv-saces-causal-effects-uncertain-statistical-surrogacy.md) (in this bank). Also targets surrogacy failure, but by choosing among estimators with an MSE criterion rather than identifying a direct effect with an IV.
- [**Many Hands Make Light Work: Long-Term Effect Inference for the Experiment Reservoir**](2026-10-28-arxiv-experiment-reservoir-surrogate-long-term-effects.md) (in this bank). Avoids the surrogate-index assumption by regressing long-term on short-term ATEs across historical experiments.
- [**The proximal surrogate index: long-term treatment effects under unobserved confounding**](https://arxiv.org/abs/2601.17712) (Hung & Chen). Same two-sample setting with proxy variables for unobserved confounding, but it still relies on surrogacy.

### Jargon buster

- **Surrogacy assumption** — the long-term outcome is independent of treatment given the short-term outcome and covariates, so there is no direct path.
- **Natural direct / indirect effect** — the ATE split into the part flowing through the mediator M and the part that does not.
- **Bridge function** — an unknown function defined by an integral equation (here solved using the IV), whose solution stands in for an unidentifiable quantity.
- **Completeness** — a condition that the IV varies enough with M for the bridge equation to have a unique solution.
- **Multiply robust** — the estimator stays consistent if any one of several sets of nuisance models is correctly specified.
- **Cross-fitting** — fit nuisance models on other folds and evaluate on the held-out fold, so ML nuisances don't bias inference.
