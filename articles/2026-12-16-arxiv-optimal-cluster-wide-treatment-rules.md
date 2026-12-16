---
id: arxiv-optimal-cluster-wide-treatment-rules
title: "Estimating optimal cluster-wide treatment rules"
source: "arXiv (stat.ME) — Jiaqi Tong & Fan Li (Yale School of Public Health)"
url: "https://arxiv.org/abs/2612.23466"
published: "2026-12"
added: "2026-12-16"
category: experimentation-causal
tags: [cluster-randomized-trials, policy-learning, optimal-treatment-rules, heterogeneous-treatment-effects, doubly-robust, orthogonal-learning, cross-fitting, informative-cluster-size, weighted-classification]
novelty: 3
sourced_via: "full-text fetch"
---

# Estimating optimal cluster-wide treatment rules

**Source:** [arXiv (stat.ME) — Tong & Li (Yale)](https://arxiv.org/abs/2612.23466) · Published 2026-12 · Added 2026-12-16
**Category:** Experimentation & Causal Inference · **Tags:** `cluster-randomized-trials`, `policy-learning`, `optimal-treatment-rules`, `heterogeneous-treatment-effects`, `doubly-robust`, `orthogonal-learning`, `cross-fitting`, `informative-cluster-size`, `weighted-classification`

## TL;DR

Some interventions can only be given to a whole cluster, such as a school or a clinic, even when they help some members and hurt others. Tong & Li prove that one rule is optimal for every nonnegative way of weighting clusters, including cluster-average and individual-average value: treat a cluster when its **cluster-average conditional treatment effect (c-CATE)** is positive. They then learn that rule with three learners written as weighted classification: IPW, AIPW and orthogonal double residual learning (ODRL). Each comes with regret bounds. Where the optimal decision boundary is nonlinear, ODRL cut mean regret by 12.5% to 97.6% relative to clustered Q-learning in simulations. In a Mexican school experiment, a tree-based ODRL rule raised estimated exam participation by 2.84 percentage points over Q-learning on held-out schools.

## 1. Business context

- **The problem.** Many decisions are made per cluster: a school adopting a programme, a clinic changing a system. Individual assignment is infeasible for logistical, political or administrative reasons, or because the intervention itself works at cluster level. A cluster-wide treatment rule (CWTR) uses baseline information about the cluster *and its members* to recommend one treatment for everyone in it.
- **Why individual rules don't transfer.** Individualised treatment rule (ITR) methods recommend a treatment per person. When member-level effects differ in sign within a cluster, those recommendations cannot all be implemented. The paper's example is a cluster whose three members have effects (4, −1, −1). The average of individual optima (4/3) is unattainable, but treating everyone still gives a gain of 2/3.
- **Prior state.** Clustered Q-learning (Song et al., 2026) assumes a homogeneous treatment contrast within each cluster, so the same treatment is optimal for every member under that model. The authors say learning a CWTR in the general nonparametric setting had been left "underexplored".
- **Weighting choice.** Clusters can be weighted equally (cluster-average value) or by size so that individuals count equally (individual-average value). The two can differ substantially when cluster size is informative.
- **Relevance to a DS team.** The same structure appears whenever a rollout decision is made per market, store, account or team while outcomes are measured on the users inside it. Cluster-randomized or switchback-style experiments then become training data for a targeting rule, not only for an average effect.

## 2. Technical details

**Setup.**
- M clusters, each of size Nᵢ ≥ 2, with cluster covariates **C** and member covariates **X**. The full baseline profile is **H** = (N, C, X), and treatment A ∈ {−1, 1}.
- Assumptions:
  - Clusters are i.i.d., with arbitrary dependence among members within a cluster.
  - Informative cluster size is allowed.
  - No unmeasured confounding given **H**, which holds by design in a CRT.
  - Positivity holds with a bound ε_M that may shrink slowly as M grows.
- **Value of a rule.** V_q(d) = E[w_q(H)·Ȳ{d(H)}] / E[w_q(H)]. A weight w = 1 gives cluster-average value and w = N gives individual-average value. An indicator weight targets a subgroup.

**Theorem 1 (common optimal rule).** For every nonnegative weight, d*(H) = sign{τ̄(H)} is an unrestricted optimal rule, where τ̄ is the c-CATE. Regret is the weighted expectation of |τ̄| over clusters where the rule disagrees with d*.
- **Practical consequence:** consistent learning of the rule "does not require correctly specifying the value weights".
- **Caveat stated by the authors:** within a *restricted* rule class (for example linear rules or shallow trees), the optimum can depend on the weight when cluster size is informative.

**Three learners.**

| Learner | Cluster score z | Notes |
|---|---|---|
| IPW | w·A·Ȳ / p̂_A | Extends outcome weighted learning (Zhao et al., 2012). Regret bound has a term linear in propensity error. |
| AIPW | w·(D₁ − D₋₁), augmented contrast from the efficient influence function | Debiased-ML value estimator; doubly robust. |
| ODRL | w·(A − ê)·(Ȳ − m̂) | Extends Tong & Li's orthogonal double residual learning via a vector Robinson decomposition of member-specific CATEs. Avoids inverse propensity weights. |

- **Fitting.** Each learner is fitted as weighted classification: label sign(z), weight |z|, with cross-fitting over whole clusters. The predictors are cluster size, cluster covariates and summaries of member covariates. Off-the-shelf R tools such as rpart and WeightSVM can then fit the rule. The method is implemented in the R package **CWTR**.
- **Why ODRL targets d\*.** The residual product has conditional mean 2π(1−π)·τ̄(H), which has the same sign as τ̄ under positivity.
- **Theorem 2.** AIPW and ODRL are Fisher-consistent, doubly robust and Neyman-orthogonal. ODRL's risk weights each error by an extra factor of 2π(1−π), which down-weights errors where one treatment is rare. In a CRT, using the known assignment probabilities removes nuisance bias in rule comparisons.
- **Proposition 3.** Under a constant known assignment probability, the ODRL score is 2π₀(1−π₀) times the AIPW score when the outcome fits are compatible, so the two learners give the same empirical minimisers. Either one can have the lower score variance.
- **Theorem 3 (regret bounds).** Regret is bounded by approximation error, a product-of-nuisance-errors term, optimisation tolerance, and a √(VC-dim/n) sampling term. These bounds cover linear and tree rules.
- **Theorem 4.** With a hinge surrogate (for SVMs and neural networks), the nuisance term stays of product order. With logistic loss, a first-order nuisance term can enter.

## 3. Impact — potential & realized

**Simulations.**
- **Design:** four data-generating processes (DGPs); M ∈ {20, 50, 100, 200} clusters of 40–60 members; ICC 0.10; informative cluster size in every DGP; 500 replications.
- **Nuisance models:** a Super Learner (mean, glm, glmnet, earth, ranger) in DGPs 2–4, with 10-fold cluster cross-fitting.
- **Results:**
  - **DGP 1** (linear, mixed model correctly specified): Q-learning had the lowest mean regret in all eight settings. At M = 200, ODRL's excess regret was 0.0088 under observational assignment and 0.0061 under randomization.
  - **DGPs 2–4** (nonlinear boundaries): ODRL reduced paired mean regret by 12.5% to 97.6% relative to Q-learning across all 24 settings. At M = 200 under observational assignment, regret was 0.0415 vs 0.2021 in DGP 2 and 0.0554 vs 0.4340 in DGP 3. The advantage was largest in DGP 4, which has opposing member effects. In DGPs 3–4, Q-learning's regret was *higher* at M = 200 than at M = 20.
  - **Among the direct learners:** IPW generally had higher regret than the orthogonal learners. ODRL beat AIPW in all 12 nonlinear observational settings, and the two coincided under balanced randomization.
  - **Misspecification factorial:** dropping a confounder from the propensity model made IPW inconsistent, and dropping it from the outcome model made Q-learning inconsistent. AIPW and ODRL kept low regret when either model was correct.
  - **Cluster- vs individual-average targets:** mean disagreement between the fitted rules was 0.08% to 6.69%. For ODRL at M = 200 it was under 1% in DGPs 1, 3 and 4, and switching targets changed regret by less than 0.0019.

**Application: Mexican school information experiment** (Avitabile & de Hoyos, 2018).
- **Data:** 3,498 students in 54 high schools (26 treated, 28 control).
- **Outcome:** recorded participation in the 2012 ENLACE exam.
- **Assignment probabilities:** known regional values of 1/2, 1/2 and 3/7.
- **Rules fitted:** linear, depth-3 tree, Gaussian-kernel SVM and neural-network rules, for each of the three learners. They were evaluated on held-out schools with a doubly robust AIPW value estimate under 5-fold outer cross-fitting.
- **Results:**
  - **Q-learning reference:** 60.21% (cluster-average) and 61.64% (individual-average).
  - **Direct learners:** 7 of 12 beat it on the cluster-average target and 10 of 12 on the individual-average target. Linear AIPW gave +2.28 pp (62.49%) and tree ODRL gave +2.84 pp (64.48%). The authors describe the latter as "about three additional students with recorded examination participation per 100 students".
  - **Target agreement:** recommendations under the two targets agreed for more than 85% of schools in 9 of 12 learners, and 88.9% to 100% for ODRL.
- **What the trees use.** The ODRL trees split first on the share of students with recorded earnings beliefs, then on prior GPA, cohort size and income reporting. The authors' "plausible" reading is that information and academic preparation are complementary.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a careful, well-tooled extension of doubly robust policy learning to "one decision per cluster"

**What's new.** Each ingredient exists already: outcome weighted learning, AIPW policy learning, R-learner-style residualisation, and weighted-classification regret bounds. The contribution is to assemble them correctly for clusters.
- Theorem 1 is the useful piece: the weighting debate between cluster-average and individual-average value does not change the unrestricted target, only the regret and the restricted-class optimum.
- ODRL avoiding inverse propensity weights makes it the natural default for clustered *observational* rollouts, where overlap is often thin.

**Why a product data scientist should care.**
- "Which markets, stores or enterprise accounts should get this?" is a CWTR question. The common practice of averaging user-level CATEs and thresholding them is close to the paper's rule, but without the doubly robust scoring or the regret guarantees.
- The simulations are also a warning: a mixed-model Q-learner with a linear contrast can get *worse* with more clusters when the true boundary is nonlinear.

**Limits.**
- The application has only 54 schools, and its gains are model-based value estimates, not a fresh test of the learned rule.
- Restricted-class sensitivity to the weights is left for future work. The authors recommend refitting across weights as a sensitivity check, which is good practice.

### Similar / related work

- [**Overlap calibration weights for optimal treatment comparison**](2026-12-16-arxiv-overlap-calibration-weights-treatment-comparison.md) (in this bank) — the ODRL criterion here is tied to the overlap-weighted ATE, the same overlap idea in a weighting estimator.
- [**Identifying and Measuring Treatment-Effect Heterogeneity across Sites through Within-Site Randomization**](2026-10-15-arxiv-within-site-randomization-effect-heterogeneity.md) (in this bank) — cluster-level heterogeneity from the design side.
- [**A Bayesian machine learning approach to direct and spillover effects in cluster-randomized trials with noncompliance**](2026-10-21-arxiv-bayesian-bart-spillover-cluster-trials-noncompliance.md) (in this bank) — another flexible-learner approach to CRTs, focused on effects rather than allocation.
- [**Conformal Policy Selection: When to Deploy AI Decisions for Targeted Intervention**](2026-10-19-arxiv-conformal-policy-selection-fdr-deployment.md) (in this bank) — unit-level targeting decisions with error control.
- [**Orthogonal double residual learning for optimal individualized treatment rules**](https://arxiv.org/abs/2608.24085) — Tong & Li, the individual-level ODRL method extended here.
- [**Leveraging machine learning to estimate individualized treatment effects in cluster-randomized trials**](https://arxiv.org/abs/2604.13406) — Li et al., a simulation comparison of member-specific CATE estimators in CRTs.

### Jargon buster

- **Cluster-wide treatment rule (CWTR)** — A rule that maps a cluster's baseline profile (size, cluster traits, member traits) to one treatment for all its members.
- **c-CATE** — The cluster-average conditional average treatment effect: the expected average gain across a cluster's members from treating it, given its baseline profile.
- **Value and regret** — Value is the expected (weighted) outcome if everyone follows the rule. Regret is how much value is lost relative to the best possible rule.
- **Orthogonal double residual learning (ODRL)** — Residualise both treatment and outcome on baseline covariates, then choose the rule that agrees with the sign of their product. Small nuisance-model errors only matter to second order.
- **Informative cluster size** — When cluster size is related to outcomes or treatment effects, so weighting clusters equally and weighting people equally answer different questions.
