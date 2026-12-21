---
id: arxiv-included-variable-bias-mismeasured-confounders
title: "Diagnosing Included Variable Bias from Mismeasured Confounders"
source: "arXiv (econ.EM) — Hu & Shum (Johns Hopkins; Caltech & Amazon)"
url: "https://arxiv.org/abs/2612.27788"
published: "2026-12"
added: "2026-12-21"
category: experimentation-causal
tags: [included-variable-bias, omitted-variable-bias, measurement-error, misclassification, proxy-variables, ml-generated-covariates, confounding, eigendecomposition-identification, wald-test, econometrics]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv listing (backlog stub)"
---

# Diagnosing Included Variable Bias from Mismeasured Confounders

**Source:** [arXiv (econ.EM) — Hu & Shum (Johns Hopkins; Caltech & Amazon)](https://arxiv.org/abs/2612.27788) · Published 2026-12 · Added 2026-12-21
**Category:** Experimentation & Causal Inference · **Tags:** `included-variable-bias`, `omitted-variable-bias`, `measurement-error`, `misclassification`, `proxy-variables`, `ml-generated-covariates`, `confounding`, `eigendecomposition-identification`, `wald-test`, `econometrics`

## TL;DR

When a binary confounder (e.g. gender) is unobserved, analysts often control for a binary ML or LLM prediction of it. The paper shows this is not automatically better than leaving it out. If the proxy's error is uncorrelated with the treatment and the proxy is informative, including it "does not increase bias or change its sign". If the error *is* correlated with treatment, an extra "contamination" term appears. The authors call it included variable bias (IVB), and the bias from inclusion can then flip sign and exceed the omitted variable bias. They propose a test of that correlation that "requires no validation data": with a binary treatment and three proxies that are conditionally independent given the confounder, the eigendecomposition of Hu (2008) within each treatment cell identifies each proxy's error rates. Simulations "show good size and power". There is no real-data application.

## 1. Business context

- **The practice being examined.** "Researchers increasingly use ML classifiers or large language models to proxy for unobserved confounders, such as gender, and control for the predicted proxy in regressions."
- **Why it can go wrong.** Leaving the proxy out leaves omitted variable bias. Putting it in absorbs part of the confounding, but if the proxy's measurement error ν = Z − Z* is correlated with the treatment X, the proxy is endogenous and "its inclusion introduces an additional bias". The authors say this can "increase the bias in the treatment coefficient and even reverse its sign".
- **A specification-search risk.** Because sign and magnitude can depend on which proxy is used, "a researcher who tries several proxies may, intentionally or not, select the specification that gives the preferred answer." The authors argue a "principled diagnostic for when a proxy is safe to include is needed."
- **Prior state.** The term "included variable bias" comes from the disparate-impact literature (Ayres 2005, 2010; Jung et al.; Souto-Maior et al.), where it means bias from controlling for variables tied to the group characteristic under study. Related statistics/econometrics work includes inference with ML-generated regressors (Battaglia et al.; Ludwig et al.), Steiner & Kim's result that adjusting for one of two correlated confounders can increase bias, and Bollinger & Minier, who show including all proxies minimizes bias under assumptions where proxy errors are not correlated with treatment. The authors state: "As far as we are aware, this paper is the first to characterize Included Variable Bias formally in econometric terms." They describe their contribution as "a test for included variable bias in such settings."
- **Affiliation note.** Shum is listed as Caltech and Amazon. The paper describes no Amazon data, product or deployment.

## 2. Technical details

**Setup.** Y = αX + γZ* + ε, with binary treatment X (q = P(X = 1)), binary unobserved confounder Z*, and K ≥ 3 binary candidate proxies A_k with error ν_k = A_k − Z*. Within treatment cell x: prevalence p_x = P(Z* = 1 | X = x), false-positive rate f_kx and false-negative rate g_kx. A proxy is *informative* if 1 − g_kx > f_kx in both cells. Error rates are allowed to depend on X. Key quantities: C = Cov(X, Z*), d_k = Cov(X, ν_k), R_k = Cov(A_k, Z*), D_k = V_X·V_Ak − (C + d_k)² > 0.

**Proposition 1 (bias with and without the proxy).**
- Short regression: α_short − α = γC / V_X (omitted variable bias).
- Long regression: α_Ak − α = γ·C·Cov(A_k, ν_k)/D_k (residual confounding) − γ·d_k·R_k/D_k (contamination).
- The contamination term is what the authors call the IVB of proxy k. It is proportional to d_k, so it arises only when the proxy's error is correlated with X. They distinguish it from the *total* bias from inclusion, which also contains residual confounding.

**Corollary 1 (two regimes).**
- (a) If Cov(ν_k, X) = 0 and the proxy is informative, α_Ak − α = λ_k(α_short − α) with 0 ≤ λ_k < 1. Inclusion "reduces the absolute bias whenever γC ≠ 0 and does not change its sign."
- (b) If Cov(ν_k, X) ≠ 0, R_k ≠ 0 and γ ≠ 0, contamination is nonzero, and the inclusion bias "can then have the opposite sign to the omitted variable bias and a larger absolute value, even when the proxy is informative." With C > 0 and r_k = R_k/V_Ak > 0, the sign flips iff d_k > C(1 − r_k)/r_k.

**Worked example (population, not simulated).** Y = 2X + 3Z* + ε, X ~ Bernoulli(.5), P(Z* = 1 | X) = .4 / .6, so the omitted variable bias is +.60.

| Proxy | (f₀, g₀) / (f₁, g₁) | Cov(ν, X) | Coefficient | Inclusion bias | Residual confounding | Contamination |
|---|---|---|---|---|---|---|
| I: orthogonal error | (.10, .15) / (.15, .10) | .000 | 2.150 | +.150 | +.150 | .000 |
| II: error correlated with X | (.01, .90) / (.90, .01) | .177 | 1.259 | −.741 | +2.502 | −3.243 |

Proxy II is still informative, but its mean error is −.354 among untreated and +.354 among treated. D falls from .060 to .011, both terms grow, and the inclusion bias has the opposite sign to the omitted variable bias and is larger in absolute value.

**What is tested.** H₀: Cov(ν_k, X) = 0. Lemma 1: for binary X, d_k = q(1 − q)Δ_k, where Δ_k = m_k1 − m_k0 and m_kx = E[ν_k | X = x] = (1 − p_x)f_kx − p_x·g_kx. So H₀ holds iff the proxy's *mean error* is the same in both treatment cells. The authors stress that H₀ restricts the mean error, not whether error rates vary with x:
- Error rates that do *not* vary with x still give Δ_k = −(f_k + g_k)(p₁ − p₀), which is nonzero whenever prevalence differs across cells and the proxy makes errors.
- Error rates that *do* vary with x can still give Δ_k = 0.

**Identification without validation data (Proposition 2).** Assumptions:
1. i.i.d. sampling with q, p_x ∈ (0, 1);
2. three proxies (A_a, A_b, A_c) mutually independent given Z* within each treatment cell;
3. rank: 1 − g_kx ≠ f_kx for proxies b and c;
4. the "anchor" proxy A_a is informative.

Within each cell, M^(x) = G_{Aa=1,Ab,Ac}^(x){G_{Ab,Ac}^(x)}⁻¹ = L^(x)D_a^(x){L^(x)}⁻¹, where the G matrices are observed joint probabilities. Following Hu (2008), the eigendecomposition recovers the error rates, and anchor informativeness fixes the eigenvalue ordering so that "Z* = 1" means the same latent state in both cells. This identifies p_x, f_kx and g_kx for every proxy, and hence Δ_k and d_k. The authors note informativeness of each proxy can therefore be assessed from the estimated error rates.

**Estimation and inference.**
- Plug in the eight cell frequencies of (A_a, A_b, A_c) within each X cell and run the two eigendecompositions with the same anchor rule.
- Theorem 1: √n(Δ̂_k − Δ_k) ⇒ N(0, J_k Σ J_k′), via the multinomial CLT and the delta method. The Wald statistic T_k = Δ̂_k / se(Δ̂_k) is asymptotically N(0, 1).
- **Proxy selection rule.** Rank candidates by |Δ̂_k|. When exactly one candidate satisfies H₀, this picks it "with probability approaching one". A proxy that is not rejected "has an IVB that we cannot distinguish from zero".

## 3. Impact — potential & realized

**Realized: Monte Carlo only.** q = .5, p₀ = .25, p₁ = .75, three conditionally independent and informative proxies:
- a: (f, g) = (.10, .10) in both cells → Δ_a = −.10 (error rates invariant to X, yet H₀ is false);
- b: (.10, .06) / (.36, .04) → m_b0 = m_b1 = .06, Δ_b = 0 (rates vary with X, yet H₀ holds);
- c: (.05, .30) / (.52, .03) → Δ_c = .145.

1,000 replications at n = 2,000 and n = 10,000. Standard errors use a numerical plug-in Jacobian and the multinomial covariance.

| n | Proxy | Δ_k | Bias | SD | SE/SD | Cover | Reject | Fail | Select b |
|---|---|---|---|---|---|---|---|---|---|
| 2,000 | a | −0.100 | 0.002 | 0.026 | 1.023 | 0.958 | 0.932 | 0.004 | |
| 2,000 | b | 0.000 | 0.001 | 0.027 | 1.005 | 0.962 | 0.038 | 0.004 | 0.961 |
| 2,000 | c | 0.145 | 0.002 | 0.027 | 1.032 | 0.960 | 1.000 | 0.004 | |
| 10,000 | a | −0.100 | 0.000 | 0.012 | 1.016 | 0.953 | 1.000 | 0.000 | |
| 10,000 | b | 0.000 | 0.001 | 0.012 | 1.022 | 0.959 | 0.041 | 0.000 | 1.000 |
| 10,000 | c | 0.145 | 0.001 | 0.012 | 1.027 | 0.961 | 1.000 | 0.000 | |

- Bias of Δ̂_k at most .002; SE ratios near one; coverage of 95% intervals .953–.962.
- Size 3.8–4.1%; power at least 93%.
- The selection rule picks proxy b in 96.1% of samples at n = 2,000 and in every sample at n = 10,000.
- "Fail" (identification or SE computation failing) was 0.4% at n = 2,000 and 0 at n = 10,000.

**Not evaluated.** There is no real-data application, no analysis of how the test behaves when conditional independence across proxies fails, and no simulation of the regression bias itself (the bias results are population algebra plus the one worked example). The paper covers binary X, binary Z* and a linear outcome model.

**Potential.** For anyone controlling for an ML- or LLM-predicted attribute, the paper gives (i) a decomposition that says *when* inclusion is guaranteed not to hurt (error uncorrelated with treatment plus informativeness), and (ii) a validation-free test and a ranking rule for choosing among several candidate proxies, which the authors present as guarding against picking whichever proxy yields the preferred answer.

**Minor source inconsistency.** Section 3 says cases with X-dependent error rates but Δ_k = 0 are considered in "the simulation results in Section 4", but the simulations are in Section 3.3 (Section 4 is the conclusion).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a crisp, useful reframing of "should I control for the classifier's guess?", built from known pieces

**What is new.** The bias decomposition is two-regressor OLS algebra, and the identification step is Hu (2008) applied cell by cell. Both are well known, the latter to the authors themselves. The value is in the framing. The safety condition is not "the classifier is accurate" or "error rates don't depend on treatment" but "mean error is equal across treatment cells". The simulation makes that vivid: proxy a has treatment-invariant error rates and is rejected, while proxy b has treatment-dependent rates and passes. Practitioners would likely get this backwards. The worked example, where a still-informative proxy turns a +.60 bias into −.74, is a good teaching case.

**Caveats a practitioner should weigh.**
- **Conditional independence is the crux.** The test needs three proxies whose errors are independent given the confounder *within each treatment cell*. Several LLMs or classifiers fed the same text (names, photos, bios) are likely to make correlated errors, and the paper does not study what happens then.
- **Prevalence differences alone trigger H₀ failure.** Δ_k = −(f + g)(p₁ − p₀) for treatment-invariant error rates. So in exactly the cases where confounding matters (p₁ ≠ p₀), any imperfect proxy with constant error rates has nonzero IVB. Passing the test needs a proxy whose error rates vary with treatment in just the way that offsets the prevalence gap. That makes the ranking rule more useful than a pass/fail reading.
- **The test targets contamination, not total bias.** A rejected proxy may still reduce bias overall (Corollary 1(b) says inclusion *can* be worse, not that it is). Once the error rates are identified, one could arguably plug them into eq. (4) to estimate the total inclusion bias or correct it directly. The paper stops at testing.
- **Scope.** Binary X and Z*, a linear outcome, simulation-only evidence.

**Who will use it.** Applied economists and analysts in disparate-impact, HR, pricing-fairness or marketing work who control for a predicted demographic. It fits naturally alongside an audit-sample approach when some ground truth can be bought.

### Similar / related work

- [**Who Is the Regression About? Auditing AI-Labeled Treatments When Effects Differ**](2026-11-17-arxiv-auditing-ai-labeled-treatments-heterogeneous-effects.md) (in this bank) — the mirror image: there the LLM label is the *treatment*, and the fix uses a stratified audit sample. Here the label is a *control*, and the test avoids validation data.
- [**Causal inference with positive-unlabeled treatments**](2026-12-08-arxiv-causal-inference-positive-unlabeled-treatments.md) (in this bank) — another misclassified binary variable in a causal estimate, handled through identification conditions on the misclassification.
- [**Inference for regression with variables generated by artificial intelligence or machine learning**](https://arxiv.org/abs/2402.15585) — Battaglia, Christensen, Hansen & Sacher; cited as related work on inference when ML outputs enter regressions.
- [**Mitigating included- and omitted-variable bias in estimates of disparate impact**](https://arxiv.org/abs/1809.05651) — Jung, Corbett-Davies, Gaebler, Shroff & Goel; cited as part of the disparate-impact literature where the term "included variable bias" originates.

### Jargon buster

- **Omitted variable bias (OVB)** — The bias in a treatment coefficient when a confounder correlated with treatment and outcome is left out of the regression. Here it is γC/V_X.
- **Included variable bias (IVB)** — In this paper, the extra "contamination" term from controlling for a mismeasured proxy whose error correlates with treatment. It can flip the sign of the estimate.
- **Informative proxy** — A binary proxy whose true-positive rate exceeds its false-positive rate (1 − g > f) in each treatment cell.
- **False-positive / false-negative rate (f, g)** — P(proxy = 1 | true = 0) and P(proxy = 0 | true = 1), allowed here to differ between treated and untreated units.
- **Eigendecomposition identification (Hu 2008)** — With three conditionally independent noisy measures of a discrete latent variable, a matrix built from their observed joint distribution has eigenvalues and eigenvectors that reveal each measure's error rates, with no ground-truth labels.
- **Anchor proxy** — The proxy assumed informative, used to order the eigenvalues so the latent "1" state means the same thing in treated and untreated cells.
- **Delta method** — Turns the sampling variance of cell frequencies into a standard error for a smooth function of them, here Δ̂_k.
