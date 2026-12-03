---
id: arxiv-e-process-stopping-rules-best-arm-identification
title: "A General Framework for E-process Stopping Rules in Best-Arm Identification"
source: "Seoul National University (arXiv stat.ML)"
url: "https://arxiv.org/abs/2611.31898"
published: "2026-11"
added: "2026-12-03"
category: experimentation-causal
tags: [best-arm-identification, multi-armed-bandits, e-processes, sequential-testing, adaptive-experimentation, generalized-linear-bandits, chernoff-stopping-rule, universal-inference]
novelty: 3
sourced_via: "full-text fetch"
---

# A General Framework for E-process Stopping Rules in Best-Arm Identification

**Source:** [Seoul National University (arXiv stat.ML)](https://arxiv.org/abs/2611.31898) · Published 2026-11 · Added 2026-12-03
**Category:** Experimentation & Causal Inference · **Tags:** `best-arm-identification`, `multi-armed-bandits`, `e-processes`, `sequential-testing`, `adaptive-experimentation`, `generalized-linear-bandits`, `chernoff-stopping-rule`, `universal-inference`

## TL;DR

In fixed-confidence best-arm identification (pick the best variant with probability ≥ 1−δ using as few samples as possible), the standard **Chernoff stopping rule** needs a hand-derived threshold for a generalized likelihood-ratio statistic. Park, Hwang and Park propose an **e-process stopping rule** instead: keep an e-process against each alternative bandit instance and stop once all of them exceed 1/δ. It recovers the Chernoff rule for Bernoulli and linear bandits and needs no custom threshold. The paper decomposes asymptotic optimality into sufficient conditions and builds an asymptotically optimal algorithm (GLBE) for generalized linear bandits.

## 1. Business context

Best-arm identification is the theory behind "find the winner fast" adaptive experiments: many creative or price variants, with sampling steered toward contenders. Existing asymptotically optimal algorithms (track-and-stop with Chernoff stopping) work, but deriving a valid threshold is hard in structured models, especially generalized linear bandits where the likelihood ratio is complex. E-processes, from anytime-valid inference, give validity by construction.

## 2. Technical details

- **Rule (Theorem 1).** Associate an e-process E_t(θ) with each parameter value θ, valid under P_θ at any stopping time. Estimate θ̂_t by minimising E_t (an ME-estimator). Stop at τ = inf{t : min over θ ∈ Alt(θ̂_t) of E_t(θ) > 1/δ}, where Alt is the set of instances whose best arm differs. Under a **Distinguishability** condition (a uniform lower bound on the growth rate of log E_t against alternatives), τ is δ-PAC for any instance with a unique best arm.
- **Shift in hypothesis structure.** Chernoff tests pairwise arm hypotheses H₀^{a,b}: μ_a > μ_b. The e-process rule tests **individual alternative instances**.
- **Optimality decomposition.** Sufficient conditions are local uniform martingale stability, allocation convergence of the sampling policy, local uniform e-process design efficiency, and distinguishability. This separates sampling-policy design from e-process design.
- **GLBE.** A universal-inference e-process for generalized linear bandits, forced exploration (exponent 2/3), lazy allocation updates, and a new concentration inequality for the regression parameter, proven asymptotically optimal.

## 3. Impact — potential & realized

**Measured (appendix simulations, Bernoulli logistic bandit, d = 2, δ = 0.1, 10 seeds per cell, 200,000-pull cap).**
- Compared with GLGapE (Kazerouni & Wein), which targets the looser (ε,δ)-PAC objective and was run with an empirical confidence normalisation, so its finite-sample guarantee is not assumed. GLBE usually stopped earlier than GLGapE at ε = Δ*, and was comparable to ε = 10Δ* on harder instances.
- Example: ‖θ*‖ = 4, K = 40: GLBE averaged 1,820 pulls, while GLGapE hit the 200,000 cap at ε = Δ* and averaged about 175k even at ε = 10Δ*. At ‖θ*‖ = 0.5, K = 10, GLBE took about 15,025 pulls against 8,524 for GLGapE at ε = Δ*.
- GLBE's stopping time tracked the instance's sample complexity T*(θ*), while GLGapE's depended strongly on the best-to-second gap.
- Experiments are small (10 repetitions) and synthetic.

**Potential.** A modular recipe: design any valid e-process for your reward model, pair it with an allocation rule, and get a δ-PAC stopping rule without deriving thresholds. The authors suggest sparse linear bandits and GLMs with dispersion as next targets.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Clean theoretical unification; practical payoff is mostly for structured reward models

Showing that Chernoff stopping is an e-process rule in disguise, and that thinking per instance removes the threshold-derivation burden, is a tidy contribution. The optimality decomposition is the most reusable part for methodologists. Industry experimentation teams rarely run pure best-arm identification, but "pick a winner among many variants with a logistic outcome model" is exactly the GLM-bandit case, where this removes a real obstacle. The empirical section is thin, and the baseline was not run under its own theoretical constants.

### Similar / related work

- [**Optimal Best Arm Identification with Fixed Confidence**](https://arxiv.org/abs/1602.04589) (Garivier & Kaufmann). Track-and-stop with the Chernoff stopping rule, which this paper recovers as a special case.
- [**Sequential Stopping Rules for LLM Reasoning**](2026-12-03-arxiv-sequential-stopping-rules-llm-reasoning.md) (in this bank). The same e-process stopping machinery applied to deciding when to stop sampling an LLM.
- [**Anytime-Valid Inference in Linear Models with Clustered Outcomes: Exact Multivariate Tests and Cluster-Robust Confidence Sequences**](2026-10-20-arxiv-anytime-valid-clustered-linear-models.md) (in this bank). Anytime-valid testing for regression-structured experiments.

### Jargon buster

- **Best-arm identification (fixed confidence)** — sample adaptively until you can name the best option with error probability at most δ.
- **δ-PAC** — "probably approximately correct": the returned arm is the best with probability ≥ 1−δ.
- **Chernoff stopping rule** — stop when a generalized likelihood-ratio statistic between the leader and every challenger crosses a threshold.
- **E-process** — a nonnegative process with expectation ≤ 1 under the null at any stopping time; crossing 1/δ is evidence at level δ.
- **Universal inference** — a split-likelihood-ratio construction that yields valid e-values without regularity conditions.
