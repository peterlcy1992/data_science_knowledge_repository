---
id: arxiv-sensitivity-bayesian-causal-binary-outcomes-copula
title: "Sensitivity analysis for Bayesian causal inference from randomized experiments with binary outcomes"
source: "arXiv (stat.ME) — Arkaprava Sanki & Tirthankar Dasgupta (Rutgers University)"
url: "https://arxiv.org/abs/2612.17635"
published: "2026-12"
added: "2026-12-16"
category: experimentation-causal
tags: [bayesian-causal-inference, sensitivity-analysis, binary-outcomes, gaussian-copula, potential-outcomes, finite-population-inference, factorial-experiments, latin-hypercube, audit-study]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "daily refresh backlog (catalog.json)"
---

# Sensitivity analysis for Bayesian causal inference from randomized experiments with binary outcomes

**Source:** [arXiv (stat.ME) — Sanki & Dasgupta (Rutgers)](https://arxiv.org/abs/2612.17635) · Published 2026-12 · Added 2026-12-16
**Category:** Experimentation & Causal Inference · **Tags:** `bayesian-causal-inference`, `sensitivity-analysis`, `binary-outcomes`, `gaussian-copula`, `potential-outcomes`, `finite-population-inference`, `factorial-experiments`, `latin-hypercube`, `audit-study`

## TL;DR

Bayesian inference for the finite-population ATE imputes each unit's missing potential outcome. That requires an assumption about how Y(0) and Y(1) depend on each other, and the data can never identify it. The existing sensitivity parameter for binary outcomes (Ding & Dasgupta, 2016) can imply negative cell probabilities, which forces posterior draws to be rejected and makes point estimates drift. Sanki & Dasgupta instead link the potential outcomes through a **Gaussian copula** and vary its latent correlation ρ. The marginal posterior draws are then unaffected, and they prove the posterior mean equals the Neyman difference-in-proportions plus O(1/N), uniformly in ρ. The method extends to 2^K factorial designs. In a 2³ lawyer-response audit experiment, the race effect stayed robust across the correlation structures and priors they tried.

## 1. Business context

- **The setting.** Binary outcomes are common in social, behavioural and biomedical experiments: responded or not, adverse event or not. Design-based, finite-population inference applies even when units are not randomly sampled from a larger population. The Bayesian version adds uncertainty quantification and priors.
- **The catch.** The Bayesian approach needs a joint model for each unit's potential outcomes, and the dependence between them is not identifiable from data. Assuming independence gives a simple imputation model, and the posterior mean ≈ the Neyman estimator. But if the potential outcomes are associated, the credible interval "may not have correct frequentist coverage probability", so a sensitivity analysis is needed.
- **Problem with the existing parameter.** Ding & Dasgupta's γ = P(Y(1)=1 | Y(0)=1) / P(Y(1)=1 | Y(0)=0) constrains the cell probabilities, so γ "cannot be varied independently of the marginal probabilities". For factorial designs, the earlier extension (Lu, 2019, using Oman's dependence model) is described as "complex and non-intuitive".
- **DS relevance.**
  - Any Bayesian A/B or multivariate (factorial) test report on a conversion-type metric for a *specific* set of units implicitly makes this independence assumption.
  - This gives a well-behaved knob to show how much the conclusion depends on it.
  - It is most relevant for small experiments, where finite-population and superpopulation answers can differ.

## 2. Technical details

**Baseline model.**
- **Priors:** Y(0) ~ Bernoulli(π₀) and Y(1) ~ Bernoulli(π₁), with independent Beta priors, so the posteriors are Beta.
- **Imputation:** each unit's missing outcome is drawn from its conditional distribution given the observed one, and repeated imputation gives the posterior of τ^FP.

**Why γ misbehaves.** For some (γ, π₀, π₁) the implied cell probabilities fall outside [0, 1], and those posterior draws of (π₀, π₁) must be rejected. The authors illustrate with the EXIST-2 everolimus trial data (nasopharyngitis in 19/79 treated and 12/39 control).
- As γ grows, the acceptance probability falls well below 1.
- The ATE point estimate trends downward, departing from the Neyman estimator.

**Gaussian copula model.**
- **Latent structure:** each unit has a latent pair (r₀, r₁) ~ N(0, [[1, ρ], [ρ, 1]]), and Y(j) = 1 if Φ(r_j) < π_j.
- **The sensitivity parameter:** ρ is the correlation of the latent Gaussians, not of the binary outcomes.
- **Imputation (Procedure 3):**
  1. Draw (π₀, π₁) from the Beta posterior.
  2. For each unit, draw latent vectors until one is consistent with the observed outcome.
  3. Read off the missing outcome from that vector.
- **Why it is stable:** rejection acts only on the latent vectors, so the posterior draws of the marginals are untouched by ρ.

**Theory.**
- **Lemma 1:** a closed form for E[τ^FP | data, π₀, π₁, ρ]. The ρ-dependence enters only through Δ_ρ = Φ₂(Φ⁻¹(π₀), Φ⁻¹(π₁); ρ) − π₀π₁.
- **Corollary 2:** at the plug-in proportions, the expression equals the Neyman estimator for every ρ.
- **Theorem 2:** with fixed Beta hyperparameters, all four cells positive and arm shares bounded away from zero, E[τ^FP | data, ρ] = τ̂ + O(N⁻¹) uniformly over ρ ∈ (−1, 1).

**2^K factorial extension.**
- **Latent structure:** a J = 2^K-dimensional latent normal with correlation matrix Σ. All C(J, 2) off-diagonal entries are sensitivity parameters.
- **Exploring Σ (Procedure 6):** a Latin hypercube design over (0,1)^D, keeping only positive-definite matrices. Attention is mainly restricted to nonnegative correlations.
- **Two parsimonious structures**, because the full space becomes "computationally prohibitive":
  1. **Compound symmetric:** one shared ρ, with small negative values also tried.
  2. **Hamming-distance structure:** the correlation ρ₋ₘ depends only on the number m of differing factor levels, with 1 ≥ ρ₋₁ ≥ ρ₋₂ ≥ … ≥ ρ₋K. This reduces the parameters to K.

## 3. Impact — potential & realized

**Two-arm example.** On the EXIST-2 data, the copula procedure keeps the ATE point estimate stable over the whole range of ρ. Under γ, by contrast, the estimate drifts (shown in the paper's Figure 2).

**Audit experiment** (Libgober, 2020).
- **Design:** a completely randomized 2³ design. 96 California lawyers (12 per cell) received emailed requests for representation in a DUI case. The emails signalled the sender's race, gender and income.
- **Outcome:** whether the lawyer responded.

**Posterior under independence** (Beta(1,1) priors, 1,000 imputations).

| Effect | Posterior mean | 95% interval |
|---|---|---|
| Race | 0.1667 | [0.0103, 0.3126] |
| Gender | 0.0881 | [−0.0574, 0.2423] |
| Income | −0.0219 | [−0.1667, 0.1458] |
| Race × Income | −0.0561 | [−0.2135, 0.1016] |

- **Race** is the only effect whose 95% interval excludes zero. This is consistent with the earlier Neymanian analysis of Pashley et al. (two-sided p = 0.04).
- **Sensitivity, Case 1 (compound symmetric).** ρ ∈ [−0.1, 0.8] was crossed with six Beta priors. The conclusion "effectively remains the same". Results were not particularly prior-sensitive, except under the prior encoding a strong race effect of 1/3.
- **Sensitivity, Case 2 (Hamming structure).** 16 Σ settings were tried: independence, three compound-symmetric settings (0.1, 0.2, 0.6) and 12 space-filling points. The authors say these did not "substantially alter the posterior point estimates", which suggests "robust evidence for a positive main effect of race across the considered sensitivity settings".
- **Noted extensions.** The superpopulation ATE π₁ − π₀ does not depend on the dependence structure. Risk-ratio, odds-ratio and log/logit factorial effects can be handled the same way.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — the right parameterisation for an old, awkward knob

**What it fixes.** Replacing γ with a latent Gaussian correlation is a familiar copula move. Here it removes a real artefact: point estimates that drift with the sensitivity parameter only because draws were rejected. The uniform O(1/N) theorem makes the fix rigorous. The Hamming-distance structure is a sensible, interpretable way to cut a 2^K sensitivity space down to K numbers.

**Reading Theorem 2 carefully.** The posterior *mean* is essentially insensitive to ρ by construction, so for this estimand the sensitivity analysis is really about the *spread* of the finite-population posterior. The text focuses on point-estimate stability, and interval behaviour across ρ appears only in the figures. For a superpopulation estimand, which is what most online A/B tests implicitly report, the dependence does not matter at all, as the authors note.

**Where it fits.** The practical niche is small experiments, such as audit studies, pilot programmes or B2B tests with a few dozen accounts. There, inference about *these* units is the goal, and analysts should show the conclusion survives plausible potential-outcome correlations.

### Similar / related work

- [**From Average Effects to Proportions Benefiting: A Tutorial on ETZ-Powered Counterfactual Individual Benefit Analysis**](2026-11-02-arxiv-etz-counterfactual-individual-benefit-proportion-benefiting.md) (in this bank) — estimands that also hinge on the unobservable dependence between potential outcomes.
- [**Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction**](2026-11-30-arxiv-partial-identification-imperfect-compliance-cross-world-correlation.md) (in this bank) — fixing an unidentifiable cross-world correlation as an explicit sensitivity knob.
- [**On the Validity of Fisher Randomization Tests under the Weak Null**](2026-11-20-arxiv-fisher-randomization-test-weak-null-binary.md) (in this bank) — design-based inference for binary outcomes from the frequentist side.
- [**Why Spotify Is Not Using Bayesian A/B Testing**](2026-09-16-spotify-bayesian-ab-testing-critique.md) (in this bank) — an industry counterpoint on when Bayesian experiment analysis adds value.
- [**On finite-population Bayesian inferences for 2^K factorial designs with binary outcomes**](https://arxiv.org/abs/1803.04499) — Lu, the earlier factorial extension that uses Oman's dependence model.
- [**Analysis and sample-size determination for 2^K audit experiments with binary response**](https://arxiv.org/abs/2503.10591) — Pashley, Libgober & Dasgupta, the Neymanian analysis of the same audit data.

### Jargon buster

- **Finite-population ATE** — The average effect for exactly the units in the experiment, as opposed to a hypothetical larger population they were drawn from.
- **Potential outcomes** — Each unit's outcome under treatment and under control. Only one is ever observed, so their joint behaviour is unknown.
- **Gaussian copula** — A way to build dependence between variables, here binary outcomes, by thresholding correlated latent normal variables. The marginal probabilities stay fixed while the correlation is varied.
- **Neyman estimator** — The simple difference in observed means (here, proportions) between the treatment and control groups.
- **Latin hypercube design** — A space-filling sampling scheme that spreads points evenly across every dimension of a parameter space.
