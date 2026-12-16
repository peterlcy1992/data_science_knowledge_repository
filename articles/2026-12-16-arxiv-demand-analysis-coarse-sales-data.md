---
id: arxiv-demand-analysis-coarse-sales-data
title: "Demand Analysis with Coarse Sales Data"
source: "arXiv (econ.EM) — Guido Deiana (NYU) & Kenneth Lai (LMU Munich)"
url: "https://arxiv.org/abs/2612.23393"
published: "2026-12"
added: "2026-12-16"
category: statistical-modeling
tags: [demand-estimation, discrete-choice, blp, partial-identification, moment-inequalities, sales-rankings, censoring, imputation-bias, instrumental-variables, support-functions]
novelty: 4
sourced_via: "full-text fetch"
---

# Demand Analysis with Coarse Sales Data

**Source:** [arXiv (econ.EM) — Deiana & Lai](https://arxiv.org/abs/2612.23393) · Published 2026-12 · Added 2026-12-16
**Category:** Statistical Modeling · **Tags:** `demand-estimation`, `discrete-choice`, `blp`, `partial-identification`, `moment-inequalities`, `sales-rankings`, `censoring`, `imputation-bias`, `instrumental-variables`, `support-functions`

## TL;DR

Product characteristics are often known exactly, but sales are often only known coarsely: as a bestseller ranking, as a group total, or as "below a reporting threshold". The usual fix is to impute shares (for example a power law on rank) and then run standard logit/BLP. Deiana and Lai show this imputation biases demand estimates. They instead treat the set of share vectors consistent with the data as the data, and characterise the sharp identified set of demand parameters with moment inequalities. In a BLP simulation with endogenous prices, their confidence sets contained the true price-taste dispersion in all 52 replications, while power-law imputation missed it in every replication (with observed-cost instruments).

## 1. Business context

- **The data problem.** Standard discrete-choice demand estimation (logit, nested logit, random-coefficient "BLP") needs exact market shares, which are inverted into mean utilities and regressed on characteristics. In many settings the paper notes that characteristics are "publicly available and precise" while sales are "coarse or unavailable altogether".
- **Three common cases the paper targets:**
  1. **Rankings.** A platform publishes a best-seller list. The common practice is a power-law share imputation from rank (Chevalier & Goolsbee 2003; Brynjolfsson et al. 2003).
  2. **Grouped products.** Sales are reported for a car model, not its trims. The common practice treats the group as one product, or assumes all versions share one unobserved quality.
  3. **Censored fringe products.** Shares below a threshold go unreported. The common practice drops them, sets them to a small constant, or folds them into the outside good.
- **Why it matters.** The authors argue these fixes "preserve point identification" but "the resulting demand estimates can be biased", with bias that "can be substantial and has unknown sign". For anyone estimating elasticities, substitution or pricing response from scraped marketplace ranks or partial syndicated data, this is the gap the paper fills.

## 2. Technical details

**Setup.** Each market has J products plus an outside good. The outside share s₀ and all characteristics X are observed. The sales data restrict the true inside shares s* to a polyhedron 𝒮 defined by linear equalities and inequalities: nonnegativity, adding-up to 1 − s₀, and the case-specific constraints.
- **Rankings:** s_j ≥ s_k whenever j is ranked above k. The k-th ranked product therefore has share at most (1 − s₀)/k.
- **Groups:** shares within a group sum to the reported total.
- **Censoring:** each unreported share lies in [0, s̄], and together they sum to the known residual.
- Any exactly observed shares can be added as further constraints.

**Identification (three steps).**
1. The data define the feasible-share set 𝒮.
2. Demand inversion maps 𝒮 to the feasible set of mean utilities 𝒟 = σ⁻¹(𝒮). This set is non-convex.
3. 𝒟 is represented by its support function h_𝒟(u) = sup over d ∈ 𝒟 of u′d. Combined with the instrument condition E[ξ | Z] = 0, this gives conditional moment inequalities u′E[X | Z]β ≤ E[h_𝒟(X,ρ)(u) | Z] for all directions u.

**Sharpness.** Theorem 1 shows the inequality-defined set equals the sharp identified set, using random-set results of Beresteanu, Molchanov & Molinari (2011). This holds even though support functions only describe the convex hull of 𝒟. It needs two conditions: a small lower bound ε > 0 on every share (ε = 10⁻⁶ in simulations, with "little to no sensitivity") and a non-atomic conditional distribution of ξ or s₀.

**Why imputation is biased.** An imputation rule picks one s̃ ∈ 𝒮. In a just-identified IV setting, the pseudo-true parameter is β̃ = β + E[Z′X]⁻¹E[Z′e], where e is the utility imputation error. The paper argues the error generally correlates with standard instruments:
- **Rankings:** a cost shock that raises a price without changing the rank leaves the imputed share unchanged, so the error correlates with cost shifters and Hausman instruments. Rival-characteristic instruments (BLP, Gandhi–Houde) also move true shares without moving imputed ones.
- **Censoring:** dropping zero-reported products selects on high ξ.
- **Grouping:** the error depends mechanically on product characteristics.

The authors summarise the result as "instrument relevance and the validity of the imputation are thus in conflict".

**Inference.**
- **Unconditional moments:** the conditional inequalities are converted using a finite, growing set of direction functions built from the instrument span. Defaults are M√T base vectors with norm-based masking cells of roughly 10–20 markets each. When some shares are observed, the directions are masked to the observed products.
- **Confidence sets:** obtained by test inversion with the many-moment-inequalities max-t test of Chernozhukov, Chetverikov & Kato (2019), using bootstrap critical values.

**Computing support functions.**
- **Exact:** for simple logit with ranking, bounded or censored shares, h_𝒟(u) is the solution of a convex program. The paper shows co 𝒟 is the intersection of a log-sum-exp constraint and the convex hull of a finite point set.
- **Approximate (nested logit, BLP, probit):** sample vertices, faces and interior points of the polyhedron 𝒮, invert demand at each, and take the maximum of u′d. This is an inner approximation that improves with more points, refined adaptively along the directions used for inference.

## 3. Impact — potential & realized

**Simple-logit Monte Carlo (Table D.1).**
- **Design:** two characteristics calibrated from Dominick's beer data (50 products, 187 store-weeks); J ∈ {20, 50}; T ∈ {50, 100, 200}; 0%, 10% or 50% of inside shares observed; 100 replications per cell.
- **Coverage:** nominal-95% sets covered the true β = (0.5, −0.5) in 91/100 to 100/100 replications. With no observed shares (ranking only) coverage was 100/100 but the sets were large. Observing some exact shares "substantially" reduced set area.

**BLP comparison against Chevalier–Goolsbee (CG) power-law imputation (Table D.2).**
- **Design:** J = 50, T = 100, endogenous Bertrand prices, random price coefficient; true (β, μ_α, σ_α) = (0.5, −3, 0.5). The full ranking plus 15 or 35 exact shares are observed; 52 replications; CG uses market-bootstrap SEs.

| Instruments | Shares | CG coverage (β / μ_α / σ_α) | CG bias in σ_α | Moment-inequality coverage |
|---|---|---|---|---|
| Observed marginal cost | 15/50 | 25% / 100% / 0% | +0.714 | 100% on all three |
| Observed marginal cost | 35/50 | 86.5% / 94.2% / 0% | +0.347 | 100% on all three |
| BLP | 15/50 | 100% / 94.2% / 3.8% | +0.506 | 100% |
| BLP | 35/50 | 100% / 100% / 59.6% | +0.251 | 100% |
| Gandhi–Houde | 15/50 | 100% / 94.2% / 5.8% | +0.505 | 100% |
| Gandhi–Houde | 35/50 | 100% / 100% / 55.8% | +0.253 | 100% |

- **Price of robustness.** The moment-inequality sets are wider: "up to 6-times as large" as CG intervals, and about twice as large in most 35-share runs. Going from 15 to 35 observed shares cut the projected length by about one-third.
- **Not shown.** There is no empirical application. All evidence is simulated. The authors say the method can be extended to partially identify supply-side parameters such as marginal costs, but leave that out of scope.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns "impute shares from ranks" into an honest identified set, with a clean argument for why imputation and IV validity clash

**What is new.** Partial identification in demand is not new; the paper cites Gandhi et al. on zero shares and Bugni et al. on unknown outside shares. What is new here is bounding the *entire share vector* jointly through linear constraints. That covers rankings, grouped totals and censoring in one framework. Two further pieces matter: the support-function trick that keeps sharpness despite a non-convex utility set, and a computational recipe that scales.

**The most useful insight for practitioners.** The bias argument holds even if you never use the estimator. Instruments are useful precisely because they move shares. A rank-based imputation does not follow those movements, so the imputation error correlates with the instruments by construction. The σ_α results (0% coverage under CG with cost instruments) make that concrete.

**Relevance for industry DS.** Marketplace and retail analysts routinely scrape best-seller ranks or work with syndicated data that suppresses small SKUs. This gives a principled way to say "here is what the ranks alone support", and to quantify how much a handful of exactly known shares (for example your own products) tightens it.

**Adoption barriers.** Grid-based test inversion over (β, μ_α, σ_α), support-function approximation and the choice of direction functions are all real engineering. There is no public code mentioned and no empirical application, so expect uptake first in IO/marketing research before analytics teams.

### Similar / related work

- [**Demand Estimation with Unobserved Stockout Substitution: Exact Likelihood Maximization**](2026-10-27-arxiv-demand-estimation-stockout-substitution-exact-mle.md) (in this bank) — another fix for incompletely observed sales in logit demand, using exact likelihood rather than bounds.
- [**What Unlinked Aggregates Still Prove: Ranker Comparisons from Exact and Differentially Private Item Counts**](2026-11-17-arxiv-ranker-comparisons-unlinked-dp-item-counts.md) (in this bank) — same philosophy of bounding a quantity over every assignment consistent with coarse counts.
- [**Lost in the Bins: Treatment Effects with Discretized Covariates**](2026-11-16-arxiv-lost-in-the-bins-discretized-covariates.md) (in this bank) — coarsened data changing what is identified, in a causal setting.
- [**Demand Estimation without Outside Good Shares**](https://arxiv.org/abs/2602.19154) — Bugni, Horowitz & Zhang (2026), partial identification when only the outside share is bounded.

### Jargon buster

- **BLP / random-coefficient logit** — Berry–Levinsohn–Pakes demand model in which consumers differ in their taste for characteristics such as price; shares are inverted into mean utilities, which are then fitted with instruments.
- **Partial identification** — When data cannot pin down a single parameter value, you estimate the *set* of values consistent with the data and report confidence sets for it.
- **Sharp identified set** — The tightest such set: every value in it can be rationalised by some data-consistent world, and no consistent value is excluded.
- **Support function** — For a set and a direction u, the largest value of u′d over points d in the set; collectively these describe the set's convex hull as a family of linear inequalities.
- **Power-law imputation** — Assigning each product a share from its sales rank via log share = κ + η·log rank, fitted on products with known shares.
