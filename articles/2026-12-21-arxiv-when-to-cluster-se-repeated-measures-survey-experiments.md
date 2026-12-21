---
id: arxiv-when-to-cluster-se-repeated-measures-survey-experiments
title: "When Should We Cluster Standard Errors in Repeated-Measures Survey Experiments? Finite-Population Inference and Moderator-Free Treatment-Effect Heterogeneity"
source: "arXiv (stat.ME) — Robinson (London School of Economics)"
url: "https://arxiv.org/abs/2612.31006"
published: "2026-12"
added: "2026-12-21"
category: experimentation-causal
tags: [cluster-robust-standard-errors, design-based-inference, repeated-measures, conjoint-analysis, finite-population-inference, sate-vs-pate, treatment-effect-heterogeneity, variance-estimation, within-subject-randomization, replication-audit]
novelty: 4
sourced_via: "full-text fetch"
---

# When Should We Cluster Standard Errors in Repeated-Measures Survey Experiments? Finite-Population Inference and Moderator-Free Treatment-Effect Heterogeneity

**Source:** [arXiv (stat.ME) — Robinson (London School of Economics)](https://arxiv.org/abs/2612.31006) · Published 2026-12 · Added 2026-12-21
**Category:** Experimentation & Causal Inference · **Tags:** `cluster-robust-standard-errors`, `design-based-inference`, `repeated-measures`, `conjoint-analysis`, `finite-population-inference`, `sate-vs-pate`, `treatment-effect-heterogeneity`, `variance-estimation`, `within-subject-randomization`, `replication-audit`

## TL;DR

In conjoints, repeated vignettes and multi-round factorials, each respondent answers several rounds and researchers routinely cluster standard errors by respondent. Thomas Robinson argues from a design-based view that whether to cluster "depends on the target estimand rather than respondents' baseline idiosyncrasies". If treatment is freshly randomized each round and there is no carryover, a respondent's baseline tendencies cancel out, so unclustered robust SEs suffice for the sample effect (SATE). Clustering is needed to generalize to a broader population (PATE). The gap between clustered and robust variance isolates cross-round covariance in *individual treatment effects*. Rescaled, that gap becomes a covariate-free estimator and test for persistent heterogeneity. In 33 published political-science experiments, switching between population and sample targets flips only 2.9% of significance calls. But 40.3% of contrasts show detectable heterogeneity, and linear covariate interactions explain a median of just 4.9% of it in-sample.

## 1. Business context

- **The practice being questioned.** In political science, repeated-measures survey experiments pool respondent-round observations in OLS and use respondent-clustered SEs. The usual justification is that within-person correlation would otherwise understate uncertainty. The author calls that intuition "incomplete" from a design-based perspective.
- **Why the intuition is incomplete.** Treatment is re-randomized every round, so a respondent's baseline quirk shifts treated and control rounds alike and "cancels out of the treatment contrast on average". What *does* create cross-round correlation in the scores that cluster-robust SEs use is respondents differing systematically in how they react to treatment.
- **SATE vs PATE.** For a population target, drawing a different sample of respondents shifts the average effect when effects are heterogeneous, and clustering captures that sampling variance. For a sample target, the respondent pool is fixed and only round-level randomization uncertainty remains. The paper says the SATE case applies to near-census elite frames (e.g. legislators) and to researchers who explicitly condition inference on a non-probability convenience sample.
- **Gap in existing tools.** Abadie, Athey, Imbens & Wooldridge (cited as AAIW 2023) already link clustering to the sampled share of the population. But their causal cluster variance (CCV) splits each respondent's rounds in half and needs both arms in each half, and their two-stage cluster bootstrap (TSCB) needs treatment variation within each respondent. The author says both "degrade or fail in surveys fielding ten or fewer rounds".
- **Heterogeneity gap.** Existing heterogeneity methods either need pre-specified, measured moderators (subgroup interactions, covariate-based ML), suffer false-positive inflation under arm-specific heteroskedasticity (random-slope mixed models), or are noisy/underidentified with few rounds (respondent-level regressions).

## 2. Technical details

**Setup.** N respondents are sampled without replacement from a finite population of M (sampled share q = N/M). Each completes J ≥ 2 rounds with binary treatment D_ij. Assumptions:
- (A1) no interference and no carryover;
- (A2) simple random sampling without replacement;
- (A3) independent round-level randomization with constant probability p;
- (A4) regularity, with both arms observed.

A3 explicitly **excludes within-respondent balancing** (e.g. forcing exactly J/2 treated rounds). That induces negative treatment correlation, breaks baseline cancellation and biases the variance gap downward.

**The variance gap.** For pooled OLS, score u_ij = (D_ij − D̄)·ê_ij. Robust variance (HC0) sums u_ij²; respondent-clustered variance (CR0) sums squared per-respondent score totals. Their difference C = V_CR0 − V_HC0 contains only cross-round products within respondents. Because D_ij − p has mean zero, baselines Y_ij(0) cancel "regardless of serial correlation". What remains estimates the cross-round treatment-effect covariance σ²_τ = Var(τ̄_i) − s²_within/(J − 1).

**Two-tier interpretation.** Under A1–A4 alone, σ²_τ is a signed covariance; its positive part is a nonparametric *lower bound* on between-respondent effect variance. Under a stronger stability assumption (constant individual effects, or i.i.d. round contexts), it point-identifies persistent heterogeneity. "Transient round noise" alone cannot make σ²_τ > 0.

**Proposition 1 (main results).**
1. **Identification:** NJ·C → (J − 1)σ²_τ regardless of baseline correlation. Under constant effects, HC2 and CR0 are asymptotically equivalent.
2. **Interpolated variance:** V̂(q) = V̂_HC2 + (1 − q)C moves continuously from clustered PATE (q = 0) to unclustered SATE (q = 1). It is deterministically non-negative and asymptotically conservative, recovering Neyman's bound at q = 1.
3. **Sharpened variance:** V̂_sharp(q) = V̂_HC2 + (1 − q)C − q·max(C/(J − 1), 0). It is non-negative "without flooring", conservative, and strictly tighter than V̂(q) whenever q > 0 and σ²_τ > 0. When round contexts (e.g. conjoint profiles) are redrawn each round and the estimand is the context-averaged SATE, it is asymptotically exact.
4. **Heterogeneity estimator and test:** σ̂²_τ = NJ/(J − 1)·C estimates σ²_τ "without covariates or distributional assumptions". One-sided tests standardized by the SD of the per-respondent cross-products (T) or an influence-function SE (T_IF) are N(0,1) under constant effects. SE_IF stays valid under heterogeneity at q = 0.

**Power.** The test's local non-centrality scales with √(NJ(J − 1)): roughly linear in rounds J but only √N in respondents, and attenuated by at most √3 as baseline correlation → 1. The author: "adding tasks yields far larger power gains per observation than expanding the respondent pool."

**Design adjustments (Table 1 and Supplement A.5–A.9).**
- *Unequal rounds per respondent:* scale each respondent's cross-product by 1/(J_i − 1) and use the unequal-J influence-function test.
- *Forced-choice conjoints:* zero-sum choices couple profiles within a task and bias the profile-level gap even under constant effects (downward in paired binary tasks, upward under linear continuous allocation). Fix: aggregate scores within task and treat tasks as the independent unit.
- *Multi-attribute / restricted designs:* estimate attributes jointly, use IPW or common-support stratification, and check baseline-level sensitivity. Off-diagonal entries of the matrix gap estimate cross-attribute effect covariances.
- *Round effects and fatigue:* additive round shifts cancel; round-varying treatment effects bias σ²_τ downward, fixed by centering residuals at round-specific arm means.
- *Respondent fixed effects:* drop all-treated/all-control respondents and introduce an incidental-parameter bias; at J = 2 heterogeneity is not identified. Pooled OLS with additive covariates or stratum FEs "is preferred for heterogeneity auditing."
- *Carryover:* purely additive lagged carryover adds zero asymptotic bias. Interactive carryover inflates adjacent-round products. A test comparing adjacent with non-adjacent pairs (T_carry, needs J ≥ 4) detects lag-dependent persistence, but non-rejection cannot rule carryover out.
- *Small samples and weights:* a closed-form CR2 correction; Hájek weighting for the heterogeneity estimator (naive WLS squares the weights in the cross-products).

**Verification.** Core finite-sample identities are machine-checked in Lean 4; asymptotic steps are proved analytically. The author states they used Claude and Google's Co-Scientist Workbench for analysis, simulations, formal verification and drafting.

## 3. Impact — potential & realized

Two kinds of evidence: Monte Carlo simulations, and a re-analysis of published experiments' replication data. No new experiment was run. *Note: the fetched full text omits the main-paper results sections, so the corpus figures below come from the abstract, introduction and Online Supplement only.*

**Simulations (Supplement B).** Eight suites, 4,198 cells × 5,000 replications (20.99 million datasets), judged against 3-MCSE tolerances (coverage ≥ 0.9408; null size ≤ 0.0592).
- Main grid (3,120 cells: N 200–2,000, J 2–20, p ∈ {0.2, 0.5}, six q values, σ_τ from 0 to 1.0 under normal, skewed and two-point shapes). Coverage passed for V̂(q) in 3,112/3,120 (99.74%), V̂_sharp in 3,101/3,120 (99.39%), and untruncated V̂_lin in 3,109/3,120. Misses were mostly at N = 200 or skewed p = 0.2 tails. Null size of T and T_IF passed in 240/240 cells.
- Symmetric Wald CIs for σ̂²_τ under-cover in small panels because the estimator is right-skewed: they passed in only 1,852/3,120 cells, with coverage as low as 0.8118.
- **Existing small-J methods break.** CCV fell back to half-splitting in 71.9% of draws at J = 3 and 44.3% at J = 5. TSCB was undefined in 100% of draws at J ≤ 5 and 62.5% at J = 10.
- **Mixed models vs variance gap.** Across 80,000 lme4 REML/LRT fits with transient treated-arm noise and no true heterogeneity, mixed-model tests gave 81.7%–98.0% false positives; the variance-gap test gave 3.5%–3.7%. (With Gaussian data the mixed model was more efficient.)
- **Power is the binding constraint.** At σ_τ = 0.25, power across the design sizes of the empirical studies had IQR 0.121–0.659. At σ_τ = 0.10, even N = 3,000, J = 20 reached only 0.429. At N = 1,000, J = 10, σ_τ = 0.25, power fell from 0.898 to 0.622 as baseline correlation rose from 0.1 to 0.9.
- Design-departure stress tests passed 126/128. The two failures were treatment-induced attrition cells, "as expected".

**Empirical audit (33 studies, 61,475 respondents, 419 contrasts).** Studies were drawn from APSR, AJPS, JOP, Political Analysis and JEPS (2018–2026) via a pre-specified, quota-based screen of 327 candidates. 31 came from an elite/political-actor keyword queue, which also captured general-population conjoints about politicians, and 2 from a non-conjoint queue. The general-conjoint queue was left unscreened once quotas were met. 26 candidates were excluded for respondent-level (not round-level) randomization and 11 for raw PII in the archive.
- **Clustering rarely matters for significance.** Median SE inflation from clustering was 1.0241. PATE-to-SATE adjustments flipped 2.9% of 95% significance calls, and 0/80 elite contrasts flipped at documented sampling shares. Near-census frames cut SEs by up to 10.2% (one AJPS 2024 study).
- **Heterogeneity is common and mostly unexplained.** 40.3% of contrasts across 26/33 studies (78.8%) show detectable heterogeneity, with a typical spread of 0.34 outcome SDs. Linear covariate interactions explain 8.5% pooled and a 4.9% median among significant contrasts in-sample. Under cross-fitting: −12.0% pooled and a 0.0% truncated median.
- **Why the two findings are consistent.** At five independent rounds, heterogeneity of 0.25 outcome SDs inflates SEs by roughly 3%, "barely shifting p-values". Yet that is individual dispersion "comparable to or larger than typical average treatment effects".

**Potential.** One extra line after any pooled-OLS fit (CR0 minus HC0) gives both a finite-population SE for any chosen q and a moderator-free heterogeneity estimate, valid from two rounds. The design-adjustment table works as a checklist for conjoints and multi-round designs.

**Limits stated by the author.** The results require independent round-level randomization and no interactive carryover. Within-respondent balancing breaks the cancellation. The positive-part estimate is only a lower bound unless effects are stable across rounds. Treating q = N/M as simple random sampling assumes ignorable nonresponse; otherwise intermediate q values serve as bounds. Wald CIs for σ̂²_τ are skewed in small panels. Power for small heterogeneity is low. Treatment-induced attrition breaks the method.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns the "should I cluster?" nuisance into a free, covariate-free heterogeneity detector, and backs it with a sobering 33-study audit

**What is new.** The core insight, that clustering is about the estimand and design rather than error correlation, is AAIW's, and the score-variance test descends from MacKinnon–Nielsen–Webb and Senn's crossover work. The contribution is making it usable at the small J that surveys actually have: plug-in estimators valid from J = 2, a sharpened finite-population bound that needs no ad hoc flooring, and the reframing of C = CR0 − HC0 as an estimate of σ²_τ. The design-adjustment table (forced-choice coupling, respondent-FE bias, the carryover diagnostic) is what keeps practitioners from misusing it. The empirical audit is the most quotable part: SE choice barely matters, but unexplained individual heterogeneity is large and widespread. Lean verification of the algebra is a nice touch.

**Relevance to online/product experimentation (my extrapolation; the paper is about survey experiments).**
- **Most A/B tests are outside the paper's scope.** In a standard user-randomized test, treatment is constant within a user, so per-user clustering (or user-level aggregation) remains necessary. The paper itself excluded respondent-level randomized studies.
- **Where it does apply.** Designs that re-randomize *within* a user independently on each exposure: per-request or per-session randomization of ranking or ads, per-impression randomized tests, or repeated in-product prompts. There the clustered-minus-robust gap is a cheap, covariate-free estimate of how much users differ persistently in their response. That is useful before investing in CATE models, and the 4.9% "explained by covariates" figure is a warning that segment cuts may miss most of it.
- **Target matters there too.** Product teams almost always want to generalize to future users (a PATE-like target, q ≈ 0), so clustering is the right default even when it changes little.
- **Assumption risk is higher online.** Carryover and learning effects across sessions are common, and many platforms balance exposure within user, which breaks A3. Run the adjacent-vs-non-adjacent carryover check, and avoid user fixed effects for this purpose.
- **Power.** More exposures per user buy power faster than more users (√(NJ(J − 1)) scaling), which is good news for high-frequency products.

**Adoption barriers.** Low power for modest heterogeneity; skewed small-panel CIs; and the strict independent re-randomization requirement. Treat the main empirical numbers with some care until the full results sections are read: the fetched text lacked them.

### Similar / related work

- [**Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think**](2026-12-14-arxiv-two-routes-validity-nonstandard-standard-errors.md) (in this bank) — a general "dual validity" argument that SE choice can be justified by the known dependence structure of the randomized regressor, the same design-based logic this paper applies to repeated rounds.
- [**Identifying and Measuring Treatment-Effect Heterogeneity across Sites through Within-Site Randomization**](2026-10-15-arxiv-within-site-randomization-effect-heterogeneity.md) (in this bank) — also uses randomization inside a cluster to identify residual, covariate-unexplained effect variance, at the site rather than the respondent level.
- [**Variance Estimation with Multi-way Clustering and Many Regressors**](2026-12-18-arxiv-multiway-clustering-variance-many-regressors.md) (in this bank) — the opposite worry: when clustering is needed, standard cluster-robust SEs can understate uncertainty in unbalanced panels with many fixed effects.
- **Abadie, Athey, Imbens & Wooldridge (2023), cited as AAIW2023** — the design-based clustering framework (CCV and the two-stage cluster bootstrap) that this paper extends to short panels.

### Jargon buster

- **SATE vs PATE** — Sample vs population average treatment effect. SATE is the average effect for the people actually in the study; PATE is the average for the broader population they were drawn from, which adds sampling uncertainty.
- **HC vs CR standard errors** — Heteroskedasticity-robust SEs treat each observation's score separately; cluster-robust SEs first sum scores within each cluster (here, respondent), picking up within-cluster correlation.
- **Variance gap (C)** — The clustered minus robust variance estimate. It contains only cross-round products within respondents, which here estimate how consistently individuals' treatment effects differ from the average.
- **Design-based inference** — Inference where randomness comes from the known random assignment (and sampling), not from a model of the outcome errors.
- **Finite-population share (q)** — The fraction N/M of the target population that was sampled. q = 1 means a census, such as nearly all legislators in a chamber.
- **Carryover** — A treatment in one round affecting answers in later rounds. Additive carryover is harmless here; interactive carryover is not.
- **Conjoint / forced-choice conjoint** — A survey design showing respondents profiles with randomized attributes. In a forced choice they must pick one profile per task, so profile outcomes are linked.
- **Influence-function SE** — A standard error built from each unit's first-order contribution to the estimator, accounting for estimated plug-in quantities.
