---
id: arxiv-designing-encouragement-experiments-partial-identification
title: "Designing Encouragement Experiments under Partial Identification"
source: "arXiv (econ.EM) — Carlos Chavez"
url: "https://arxiv.org/abs/2612.27973"
published: "2026-12"
added: "2026-12-18"
category: experimentation-causal
tags: [experimental-design, encouragement-design, partial-identification, marginal-treatment-effects, honest-confidence-intervals, minimax, price-experiments, noncompliance, budget-allocation, pilot-studies, second-order-cone-programming]
novelty: 4
sourced_via: "full-text fetch"
---

# Designing Encouragement Experiments under Partial Identification

**Source:** [arXiv (econ.EM) — Carlos Chavez](https://arxiv.org/abs/2612.27973) · Published 2026-12 · Added 2026-12-18
**Category:** Experimentation & Causal Inference · **Tags:** `experimental-design`, `encouragement-design`, `partial-identification`, `marginal-treatment-effects`, `honest-confidence-intervals`, `minimax`, `price-experiments`, `noncompliance`, `budget-allocation`, `pilot-studies`, `second-order-cone-programming`

## TL;DR

In an encouragement experiment you randomize an incentive (a price, subsidy or coupon), and people then decide whether to take the treatment. If the policy you care about reaches people whom no incentive moves, its effect is only partially identified, and a bigger sample does not fix that. Chavez chooses the incentives, the sample size at each one and the estimator together, so that the worst-case bias-aware confidence interval is as short as possible within a budget. For a fixed grid of candidate incentives this is a convex (second-order cone) program. The best designs are often unusual: equally spaced take-up rates can be suboptimal, the "direct" two-arm comparison can lose to a biased design, and an expensive universal-take-up arm can be worth dropping. The paper also proves a large-budget lower bound on the length of any honest interval. In a calibration to a Ghana water-filter experiment, the optimal design cuts the worst-case interval by 51–54% for the main running-example target and by about 70% for the ATE, compared with the original three posted prices.

## 1. Business context

- **The setting.** Price, subsidy and coupon experiments for health products, and, as the paper notes from the marketing literature, multi-cell promotion and advertising experiments that estimate marginal treatment effects. The researcher controls the incentive, not the take-up decision.
- **The pain.** The policy that motivates the study often cannot be run as an arm, for example "every household uses the product" when even a free product is not taken by all. The target then depends on people no arm reaches, and "a larger sample does not remove this uncertainty."
- **The design trade-off.** Adding arms can shrink what remains unidentified, but it also spreads a fixed budget over more incentives. Arms also cost different amounts: a low price costs more when more people buy the subsidized product.
- **The gap.** Existing bounds for weighted marginal-treatment-effect parameters (Mogstad, Santos & Torgovitsky 2018; Marx 2024) take the instrument's support as given. Here that support is a choice. Maringgele & Etesami (2026) choose experiments from a finite menu to shrink causal bounds but ignore sampling error. Epanomeritakis & Viviano (2025) choose experiment, allocation and estimator together, but their partial identification comes from bias in observational data and they minimize regret, not interval length.

## 2. Technical details

**Model.** A latent-index treatment model (Heckman & Vytlacil 2005): D = 1{U ≤ p(Z)}, with U uniform resistance to treatment and p(Z) the take-up rate (propensity) the incentive induces. Potential outcomes lie in [0,1]. Targets are weighted integrals of the marginal treatment effect, θ = ∫ w(u){m₁(u) − m₀(u)} du. Examples: ATE (w = 1), complier effects, and policy-relevant effects. The running example is **w(u) = u**, which puts more weight on hard-to-persuade people.

**Two information structures.**
- **Full model:** the researcher records who takes the treatment, so each arm yields treated and untreated moments T(p) = E[YD] and C(p) = E[Y(1−D)].
- **Mean-only model:** only the outcome mean μ(p) = T(p) + C(p) is recorded.

**Identification as approximation (Proposition 1).** The worst-case width of the identified set equals the L1 error of approximating w by step functions that jump only at the experiment's propensities. This is done once for the treated side and once for the untreated side. In the mean-only model, both approximations must share coefficients. The width splits into *extrapolation* (beyond the lowest and highest arms) and *interpolation* (between arms). For the ATE only extrapolation matters, and the width is p₁ + (1 − p_K).

**Arm placement (Corollary 1).** For w(u) = u with full support, the optimal J arms sit at p_j = (3j − 1)/(3J − 1), with width 3/{2(3J − 1)}. With three arms the best design is (0.25, 0.625, 1), width 0.1875. Equally spaced arms at 0, 0.5, 1 leave 0.25 "even with an infinite sample". Width falls only at rate 1/J.

**Value of recording take-up.** With top attainable propensity H < 1 and dense arms, observing treatment status reduces the width by between 42 and 49% for H between 0.5 and 0.9 (results the author says are not new).

**Design criterion.** Affine estimators θ̂ = Σ_k {a_k · mean(D(Y−½))_k + b_k · mean((1−D)(Y−½))_k}. Worst-case bias b̄ is half the sum of the two L1 approximation errors. Worst-case variance per arm is {a_k² p_k + b_k²(1−p_k)}/4. With per-observation cost c_k and budget B, the allocation follows a square-root rule, n_k ∝ s_k/√c_k. The criterion is the additive bias-aware length L = 2b̄ + (2z/√B) Σ √c_k s_k. For a fixed grid of candidate propensities, choosing arms, allocation and estimator is a **second-order cone program**. Multiple targets sharing one allocation are handled by a convex reformulation plus bisection. This controls each interval separately, not simultaneously. Inference uses the shorter Armstrong–Kolesár (2018, 2020) folded-normal critical value.

**Analytical results.**
- **Proposition 2 (closed form, w(u) = u, equal costs, full support).** The optimal design uses a *continuum* of propensities plus an atom at universal take-up, which gets close to half the budget. Gain over the best unbiased continuous design: 13.7% at B = 100, 5.1% at B = 1,000, 0.6% at B = 100,000. With cost 1 + 9p² the gains are 39%, 25% and 15% at B = 100, 300 and 1,000. The p = 1 arm gets no budget at B = 100 and close to half at B = 300. A sufficient condition for dropping it: τ√c(1) > 1.
- **Proposition 3 (direct experiment can lose).** For a contrast between propensities l < r with equal costs, the unbiased two-arm comparison is not optimal when r − l < τ(l + r) or r − l < τ(2 − l − r). Example: l = 0.8, r = 0.9, τ = 0.08 gives 0.16 for the direct design vs 0.146 for a shrunk one. In the Ghana calibration for three price contrasts, however, the optimum coincided with the direct experiment.
- **Proposition 4 (endpoint designs).** If w is constant on the attainable support [l, r] and cost is concave, there is an optimal design that uses only l and r. This covers the ATE, the effect on never-takers and the effect of universal take-up. With convex cost 1 + 9p², interior arms helped by 0.002 in one check.
- **Proposition 5 (restricted support H < 1).** The optimum has a continuum from 0 to a cutoff, *no arms* in a gap just below H, and an atom at H. In Table C.1 the atom takes 35–48% of the budget. The full model was 19–43% shorter than mean-only across the cases checked.

**Minimax frontier (Theorem 1, main theoretical result).** For step weights (including the ATE) and for w(u) = u on [0, H], with known propensities and concave costs: every nonadaptive design within budget and every uniformly asymptotically honest interval satisfy liminf √B(L_B − W) ≥ z_{1−α} M. Here W is the irreducible worst-case width under the best incentives and M is given in closed form. For the ATE, M = √(r·c(r)) + √((1−l)·c(l)). The bound does not restrict the estimator. It also covers a pilot that records only take-up decisions, because a researcher who knew the rates could simulate that pilot. It is attained by the Armstrong–Kolesár interval with a few-arm design (step weights) or a dense stratified design (w(u) = u). At moderate budgets the frontier is close: within 0.002 from B = 100 for the ATE on the Mwanza support, and a ratio of at most 1.061 at B = 50 and below 1.003 from B = 1,000 for the other designs checked.

**Inference and unknown take-up.**
- Proposition 6 gives uniform asymptotic coverage when no single observation dominates (Δ_B → 0). Hoeffding and Bernstein finite-sample intervals are also given, plus cluster-robust versions.
- Continuous designs are run by randomizing the incentive per individual with importance weighting. Rounding a fine-grid allocation to integers can leave a single arm: interval length 0.96 vs 0.41 with individual or stratified randomization at B = 50.
- **Plugging in estimated propensities is unreliable.** For the chlorine target, coverage over fixed processes fell to 0.001 with raw estimates and 0.48 with isotonic ones. Robust procedures that build pilot bands and add the error to the bias had observed coverage ≥ 0.953 in every case.
- **No-information benchmark.** Because take-up is observed, there are estimators whose worst-case bias and variance do not depend on the arm's propensity. The best such design solves a one-dimensional problem (eq. 7).
- **Bids vs decisions.** A pilot that elicits willingness to pay (BDM bids) gives a uniform band about six times narrower. Robust lengths for the running example were 0.56, 0.38 and 0.14 at B = 300, 1,000 and 10,000, against a benchmark of 0.80, 0.78 and 0.76. A decisions-only pilot first beats the benchmark at B = 1,000 (0.71 vs 0.78).

## 3. Impact — potential & realized

**Realized (calibrations, simulations and re-analysis; no new field experiment was run).**
- **Ghana water filters (Berry, Fischer & Guiteras 2020), 786 households, outcome = share of young children with diarrhea.** The bids are treated as a known take-up curve and the original budget is re-spent counterfactually:

| Design | w(u) = u criterion (survey cost 5 / 20 cedis) | ATE criterion (5 / 20) |
|---|---|---|
| Posted prices 2, 4, 6 | 0.427 / 0.426 | 0.492 / 0.493 |
| Best ≤ 3 prices | 0.316 / 0.306 (−26% / −28%) | 0.146 / 0.145 (−70% / −71%) |
| 17 prices, equal n | 0.243 / 0.243 (−43%) | 0.252 / 0.252 (−49%) |
| Optimal over 41 prices | 0.210 / 0.198 (−51% / −54%) | 0.146 / 0.145 (−70% / −71%) |

  For the ATE the gain comes from placing prices at zero and at a price where no one buys. For w(u) = u the optimal design spends about 55% of the budget at a price of zero. For all 78 pairwise price-policy contrasts sharing one allocation, the largest criterion was 0.394 (unbiased difference in means at every price), 0.328 (mean-only estimator) and 0.314 (full model). So most of the gain comes from borrowing across prices.
- **Malawi chlorine (Dupas et al. 2023).** Free coupons raise chlorine use only to about one third of households (0.36 in Mwanza, 0.30 in Neno), so the attainable support is short. Recording chlorine use cut the worst-case design criterion by 25–33%. The identified ATE set has width 0.68 (Mwanza) and 0.73 (Neno) when chlorine use is recorded, vs 0.82 and 0.87 with outcome means only.
- **After the experiment.** Estimated bounds are much shorter than the design-stage worst case. For example, the ATE set is [−0.25, 0.01] in the Ghana three-price group (interval length 0.44) and [−0.21, 0.47] in Mwanza. None of the intervals excludes zero. In the 17-price bidding group (about 20 households per price), delta and bootstrap intervals undercovered in simulation (83–91%).
- **Pilot splitting on real data.** Splitting off a pilot to choose coefficients for the arms that were actually run rarely helped. A decisions-based pilot lengthened the ATE interval. Bid-based pilots shortened w(u) = u intervals from 0.81 to 0.63–0.65.

**Potential.**
- A ready-made, convex recipe for pricing and promotion tests where the decision-relevant counterfactual (universal adoption, very high prices) lies outside what any arm can reach.
- A planning-time guarantee: before collecting data you can compute the irreducible width W and how fast the sampling term falls (∝ 1/√B), which tells you what extra budget can buy.
- Concrete design rules: record take-up, place incentives where the target puts weight, consider endpoint-only designs for flat-weight targets, and prefer bid elicitation for learning take-up when the mechanism permits it.

**Limits stated by the author.** Outcomes must be bounded in [0,1]. Results assume the latent-index model with monotone take-up and that the incentive affects outcomes only through treatment, which may fail in the chlorine application. Theorem 1 needs known or pilot-learned propensities, nonadaptive designs and concave costs, so designs computed with the convex cost 1 + 9p² are optimal only for the criterion. Proposition 5 is conditional on a scalar equation having an admissible solution, which was verified numerically for nine cases. Design-stage lengths are worst cases, and coverage relies on normal approximations that can fail with very small arms. The bid-based pilot assumes eliciting a bid costs the same as observing a decision and that bids reveal the true purchase threshold. In Ghana, the share of bids at or above 2, 4 and 6 cedis (0.76, 0.32, 0.12) was below posted-price take-up (0.93, 0.46, 0.19).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns the instrument's support from a given into a design variable, and backs the design with a matching minimax lower bound

**What is new.** MTE bounds and bias-aware (Armstrong–Kolesár) intervals are both established tools. Making the *support of the instrument* the design variable, and pricing extrapolation, interpolation and sampling error on one scale, is the step forward. The "identification as L1 approximation" view makes arm placement a tractable calculus problem. The frontier theorem is the strong part: it bounds *any* honest interval, not just affine estimators, and simple designs attain it.

**What a working data scientist should take from it.**
- If you run price or promo tests to learn about a policy you cannot fully implement (100% adoption, a price nobody pays), report the irreducible width up front. Do not pretend sample size will close it.
- Log who took the treatment, not just the outcome. In the paper this cut the worst-case identification width by 42–49% under restricted support and the Malawi design criterion by 25–33%, though only 2–5% in the equal-cost, full-support case.
- For ATE-like targets, two extreme incentives with a tuned allocation beat a ladder of middle prices. Evenly spaced cells are a habit, not an optimum.
- Do not plug estimated take-up rates into a design as if they were known. The coverage collapse (to 0.001 in one case) is the most practically alarming number in the paper.
- If you can elicit willingness to pay (bids, BDM-style), it is a much more efficient pilot than a few posted prices.

**Adoption barriers.** The framework assumes bounded outcomes, a single latent-index take-up model and nonadaptive designs. Online platforms often have unbounded metrics (revenue) and adaptive allocation. Worst-case intervals are conservative by design, and the post-experiment bounds were much shorter. That makes the frontier more useful for budget planning than for reporting. Expect uptake first among development economists and pricing/promo experimenters who already think in terms of marginal treatment effects.

### Similar / related work

- [**Combining Confidence Intervals Across Data Sources for Partially Identified Causal Effects**](2026-12-04-arxiv-combining-cis-partially-identified-causal-effects.md) (in this bank) — inference for partially identified effects. It combines intervals across existing studies rather than choosing the experiment.
- [**Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction**](2026-11-30-arxiv-partial-identification-imperfect-compliance-cross-world-correlation.md) (in this bank) — sharp ATE/LATE bounds under noncompliance with a binary instrument, from the identification side.
- [**Informative Local Average Treatment Effects Using Propensity Scores**](2026-11-24-arxiv-informative-late-propensity-scores.md) (in this bank) — also links IV effects to marginal treatment effects through propensity scores.
- [**Minimax designs and estimators for causal inference under network interference**](2026-11-17-arxiv-minimax-designs-estimators-network-interference.md) (in this bank) — joint minimax design and estimator choice in a different setting (interference).
- [**The Science of Price Experiments in the Amazon Store**](2026-09-08-amazon-price-experimentation.md) (in this bank) — industrial price-experiment designs, where the design choices are driven by constraints on randomization.
- [**Learning what to learn: Experimental design when combining experimental with observational evidence**](https://arxiv.org/abs/2510.23434) — Epanomeritakis & Viviano (2025); also chooses experiment, allocation and estimator jointly, but under regret and with partial identification from observational bias.
- [**Optimal experiments for partial causal effect identification**](https://arxiv.org/abs/2605.06993) — Maringgele & Etesami (2026); budget-constrained choice from a finite menu of experiments to shrink causal bounds, without sampling error.
- [**Experimental design for policy choice**](https://arxiv.org/abs/2609.10971) — Higbee (2026); adapts assignment toward a later policy decision.
- **Optimal inference in a class of regression models** — Armstrong & Kolesár (Econometrica 2018); the bias-aware interval used for both design and inference.

### Jargon buster

- **Encouragement experiment** — An experiment that randomizes an incentive (price, coupon, subsidy) rather than the treatment itself; people then choose whether to take up the treatment.
- **Marginal treatment effect (MTE)** — The treatment effect for people at a given level of "resistance" to treatment. ATE, complier effects and policy effects are all weighted averages of it.
- **Partial identification** — Even with infinite data, the parameter is only known to lie in a set (here, because some people are never moved by any offered incentive).
- **Bias-aware (honest) confidence interval** — An interval widened by the estimator's worst-case bias, so it keeps its coverage across all data-generating processes allowed by the model.
- **Full vs mean-only model** — Whether the analyst records who took the treatment (full) or only the average outcome per arm (mean-only); the former separates treated and untreated responses.
- **Minimax frontier** — The shortest interval length any design and any honest procedure can guarantee: irreducible width W plus a sampling term z·M/√B.
- **BDM bid elicitation** — Becker–DeGroot–Marschak mechanism: participants state a willingness to pay, and a random price determines whether they buy. Each bid reveals one point of the take-up curve at every price.
