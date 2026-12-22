---
id: arxiv-denoised-ipw-rank-weighted-average-treatment-effects
title: "Denoised IPW: Efficient Covariate Adjustment for Rank-Weighted Average Treatment Effects in Randomized Experiments"
source: "arXiv (econ.EM) — Mingqian Guan (University of Osaka; Kobe University)"
url: "https://arxiv.org/abs/2612.35511"
published: "2026-12"
added: "2026-12-22"
category: experimentation-causal
tags: [uplift-modeling, qini-coefficient, autoc, rank-weighted-average-treatment-effect, variance-reduction, covariate-adjustment, aipw, semiparametric-efficiency, treatment-targeting, half-sample-bootstrap]
novelty: 4
sourced_via: "full-text fetch"
---

# Denoised IPW: Efficient Covariate Adjustment for Rank-Weighted Average Treatment Effects in Randomized Experiments

**Source:** [arXiv (econ.EM) — Mingqian Guan (University of Osaka; Kobe University)](https://arxiv.org/abs/2612.35511) · Published 2026-12 · Added 2026-12-22
**Category:** Experimentation & Causal Inference · **Tags:** `uplift-modeling`, `qini-coefficient`, `autoc`, `rank-weighted-average-treatment-effect`, `variance-reduction`, `covariate-adjustment`, `aipw`, `semiparametric-efficiency`, `treatment-targeting`, `half-sample-bootstrap`

## TL;DR

Uplift teams judge a targeting rule with the Qini coefficient or AUTOC, both rank-weighted average treatment effects (RATEs), and these estimates are noisy. This paper derives the best achievable precision for RATEs. It also shows that standard covariate adjustment (AIPW) can make them *less* precise than no adjustment, because errors at the top of the ranking carry large weights. The fix, denoised IPW (DIPW), subtracts a prediction of the outcome and learns how much to subtract by least squares weighted by the squared rank weights. Asymptotically it is at least as precise as both IPW and AIPW with the same prediction. In an 83,316-household water-conservation experiment, DIPW using last summer's water use would match the precision of AIPW with a 34–61% smaller sample.

## 1. Business context

- **The decision.** With a limited budget for letters, coupons or outreach, a rule ranks people by expected benefit. Before adopting it, you need evidence that the ranking beats treating people at random.
- **Why it is hard.** Individual treatment effects are never observed, so rules are scored in a randomized experiment by comparing arms among the people ranked first. Those experiments are "often small and costly to enlarge", and part of the sample may be used up training the rule.
- **Two metrics.** The Qini coefficient's rank weights fall linearly down the ranking. AUTOC's weights grow without bound toward the top, so it depends mostly on the people ranked first.
- **Open questions.** How precise can a RATE estimator be, and when does covariate adjustment help? Yadlowsky et al. (2025), who unified these metrics as RATEs, recommend AIPW scores.
- **The motivating example.** A Georgia water utility mailed conservation letters. A natural rule is to mail last summer's heaviest users first.

## 2. Technical details

**Setting.** A randomized experiment with known treatment probabilities p(X), no interference, and a fixed ranking rule. The estimator is a rank-weighted average of per-person scores.

**One family of scores.** Take the outcome, subtract a function of covariates B(X), called a *denoiser*, then apply inverse probability weights. Because the weights average to zero given X, any B leaves the target unchanged and only alters the noise.
- IPW uses B = 0.
- AIPW uses an outcome prediction with its coefficient fixed at 1.
- DIPW uses a + c·B and learns a and c.

**Variance identity (Theorem 3.4).** The asymptotic variance equals the efficiency bound plus the squared, *rank-weighted* distance between your denoiser and the optimal one, B* = (1 − p)·μ₁ + p·μ₀. Three consequences:
- AIPW beats IPW only if its denoiser is closer to B* than zero is, in that weighted distance.
- The answer can differ between metrics. The top 5% of the ranking carries half of the total squared weight under AUTOC, against 13.6% under Qini and 5% for the average effect.
- In the paper's example, a denoiser that is badly off for the top 5% and exact elsewhere removes 80% of the excess variance for the average effect and 46% for Qini, but doubles it for AUTOC.

**DIPW recipe**

1. Cross-fit a denoiser. A pooled outcome regression on both arms is the suggested default, and it equals the optimal target when assignment is 50/50.
2. Rank the sample and attach the rank weights of the chosen metric.
3. Regress the IPW score on the weight and the weighted denoiser, weighting by squared rank weights.
4. Plug the residualized scores into the usual RATE formula.
5. Get intervals from a half-sample bootstrap that re-ranks each half but does not refit the model.

**Guarantees.** DIPW is asymptotically normal with no rate condition on the fitted model, and never asymptotically worse than IPW or AIPW with the same denoiser ("no harm"). It reaches the efficiency bound if B* is a linear function of the denoiser. Several denoisers can be combined in the same regression.

## 3. Impact — potential & realized

**Simulation.** 3,000 observations, 50 covariates, random-forest denoisers, treatment explaining under 2% of outcome variance.
- Coverage of nominal 95% intervals was 93.8–95.4% for all three scores.
- DIPW intervals were 19–21% shorter than AIPW's with a 50/50 split and 30–34% shorter with 20% treated. AIPW would need a sample 1.5–2.3 times as large to match.
- DIPW used one pooled forest and AIPW two arm-specific forests, so the gap reflects both the learned coefficient and the better-fed model.

**Field data.** Cobb County, Georgia: 11,676 households mailed the strongest letter and 71,640 controls.

| Score | Qini, 95% CI | AUTOC, 95% CI |
|---|---|---|
| IPW | 0.33 [0.02, 0.64] | 1.75 [−0.33, 3.81] |
| AIPW, last summer's use | 0.37 [0.21, 0.54] | 1.21 [−0.09, 2.53] |
| DIPW, last summer's use | 0.38 [0.25, 0.51] | 1.49 [0.52, 2.39] |
| DIPW, two denoisers | 0.40 [0.28, 0.52] | 1.62 [0.70, 2.48] |

*(Thousands of gallons per household for Qini and per letter for AUTOC.)*

- **Why the fixed coefficient fails.** Heavy users regress to the mean: the top tenth of controls fell from 108 to 85 thousand gallons with no letter. The learned coefficients were 0.65 (Qini) and 0.59 (AUTOC), not 1.
- **What the rule is worth.** Averaged over budgets, it is estimated to save 46% more water than mailing at random.
- **Power.** To detect that Qini gain with 80% power, the author estimates about 15,600 households for DIPW with two denoisers, 29,300 for AIPW with last summer's use, and 105,200 for IPW.

**Limits.** The guarantee is asymptotic and needs known treatment probabilities, so it is a tool for experiments rather than observational data. Comparing two rules jointly is left for future work.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — CUPED for Qini curves, with a proof that it cannot hurt asymptotically and a warning that plain AIPW can

**What is new.** For average effects, "learn the coefficient, don't fix it at one" is old: it is what CUPED and Lin's regression adjustment do. Carrying it to rank-weighted metrics takes real work, because the weights are estimated from the same data and unbounded for AUTOC. The variance identity is the keeper: it says exactly when adjustment helps and why the answer changes with the metric.

**What to do with it on Monday.** If you evaluate uplift models by Qini and use "outcome minus pre-period outcome" as your adjustment, you are fixing the coefficient at one. Your ranking probably also leans on that same pre-period variable, so the people at the top are the ones who regress most. That is where the rank weights are largest. Learning the coefficient takes one weighted regression.

**Caveats**
- *No harm is a large-sample promise.* For AUTOC a handful of top-ranked people dominate both the estimate and the regression that sets the coefficient. The smallest subsample tested has 1,000 households.
- *Coefficients depend on the metric*, so Qini and AUTOC from the same experiment use different adjusted scores. Decide on the metric first.
- *A more precise Qini is still a relative measure.* It says the ranking beats random, not that treating the top group pays for itself.

**Who will use it.** Marketing-science and growth teams with small holdouts, where a 20% treated share is common and arm-specific models starve.

### Similar / related work

- [**Optimal Variance Reduction in Randomized Experiments**](2026-11-09-arxiv-optimal-variance-reduction-randomized-experiments-najmi-keselman.md) (in this bank) — optimal variance reduction for average effects, the unweighted relative of this problem
- [**LCM-Promo: An LLM-Based Uplift Model for Promotion Allocation**](2026-10-28-arxiv-lcm-promo-llm-uplift-promotion-allocation.md) (in this bank) — an uplift model for promotion allocation, the kind of rule these metrics grade
- [**Ensuring Trustworthy Online A/B Testing: Addressing Five Key Questions on CUPED**](2026-10-02-arxiv-cuped-five-questions-bytedance.md) (in this bank) — pitfalls of CUPED-style adjustment in production A/B tests
- [**B-SLIM: BART Sparse Linear Interactions Model for Heterogeneous Treatment Effects**](2026-11-30-arxiv-b-slim-bart-sparse-linear-interactions-hte.md) (in this bank) — estimates heterogeneous effects, the step before evaluating a ranking
- [**Lin (2013)**](https://arxiv.org/abs/1208.2301) — regression adjustment that cannot hurt asymptotic precision for the average effect

### Jargon buster

- **Uplift modelling** — Predicting who will change behaviour *because of* a treatment, rather than who will simply buy.
- **Qini coefficient** — A summary of how much better a targeting rule does than random targeting, averaged over budgets.
- **AUTOC** — A similar summary that puts much more weight on the people ranked first.
- **RATE** — Rank-weighted average treatment effect, the family containing both.
- **Inverse probability weighting (IPW)** — Weighting each person by one over the chance of the arm they received, so arms are comparable.
- **AIPW** — IPW plus an outcome prediction that removes predictable noise.
- **Semiparametric efficiency bound** — The lowest large-sample variance any well-behaved estimator can reach without extra assumptions.
- **Regression to the mean** — Extreme values tend to be followed by less extreme ones, even with no intervention.
