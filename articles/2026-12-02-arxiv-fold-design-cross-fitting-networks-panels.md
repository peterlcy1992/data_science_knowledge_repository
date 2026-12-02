---
id: arxiv-fold-design-cross-fitting-networks-panels
title: "Fold Design for Cross-Fitting on Networks and Panels"
source: "Gradina (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.01764"
published: "2026-12"
added: "2026-12-02"
category: experimentation-causal
tags: [double-machine-learning, cross-fitting, network-interference, panel-data, max-cut, fold-design, variance-reduction, spatial-dependence, simulation]
novelty: 4
sourced_via: "full-text fetch"
---

# Fold Design for Cross-Fitting on Networks and Panels

**Source:** [Gradina (arXiv stat.ME)](https://arxiv.org/abs/2612.01764) · Published 2026-12 · Added 2026-12-02
**Category:** Experimentation & Causal Inference · **Tags:** `double-machine-learning`, `cross-fitting`, `network-interference`, `panel-data`, `max-cut`, `fold-design`, `variance-reduction`, `spatial-dependence`, `simulation`

## TL;DR

When units share noise through a network, the way you split them into cross-fitting folds changes the variance of a double machine learning (DML) estimate. The paper shows the variance-minimising split is a **balanced maximum cut**: put correlated neighbours in *different* folds. That is the opposite of the "keep neighbours together" habit borrowed from spatial cross-validation. In simulations with few independent clusters, the designed split cut MSE by 4–43% against a random split, while neighbour-keeping splits raised it by up to 42%. Under fold-mean nuisances the gain shrinks as O(1/g) in the number of independent clusters g.

## 1. Business context

Teams use DML to estimate direct and spillover effects on panels of linked units: geo regions, marketplace cells, social-network users, transport zones. Recent work (Balkus et al., 2026) shows that a random split made as if units were independent keeps cross-fitting valid under dependence. But nothing said *which* valid split has the smallest variance. Practitioners fall back on two habits. One is to keep neighbours in the same fold, as spatial CV does to keep prediction error honest. The other is to randomise. With few clusters, which is typical of geo experiments and city-level marketplace panels, the split choice is a free precision lever: no extra data, just a better partition. Getting it wrong costs precision without being visible.

## 2. Technical details

- **Setup.** Partially linear model Y = θD + h(X) + ε, with n units over p periods and K balanced folds of whole units. Nuisances come from a cross-fit linear smoother P (no same-fold rows). The design objective is the plug-in variance V = tr(RCRS)/tr(RS)², where R = (I−P)ᵀ(I−P), C is the noise covariance and S the regressor covariance. Noise follows **delayed network interference**: a shell-d neighbour's shock arrives after δd periods, with AR(1) persistence φ, and x = φ^δ.
- **Theorem 1 (exact reduction).** Under fold-mean nuisances with a regressor i.i.d. across units, V is exactly affine in one statistic: the *same-fold mass* of the contracted noise covariance. The slope is proportional to r⁴−1 > 0, with r = K/(K−1), for every K ≥ 2. Between-fold noise contrasts are weighted r⁴ (16 at K=2) against 1 within folds. So minimising variance is a **max-weight balanced cut** (max-bisection at K=2). Keeping neighbours together solves the minimum bisection instead.
- **Prop. 2.** For a Gaussian regressor, the exact expected conditional variance keeps the same structure. At T = I it has the same optimal designs, and the plug-in "slightly overstates a design's gain and never reverses it."
- **Prop. 3 / Lemma 2.** For any linear smoother with a split-free kernel (e.g. ridge with averaged Gram matrices), the reduction holds to first order with a kernel-reweighted covariance. This comes with a uniform remainder and suboptimality bound when the smoother is contractive. The first-order coefficients can be badly off: for fold means at n=12 the slope is 2.8× too small, and over 192 cases the first-order variance is negative in 17. The paper therefore ranks and gates with the full functional V_P.
- **Cycles (Thms. 5–8).** With one spillover shell there is an exact threshold law between parity (alternating) and stripes (0011). The optimal patterns are minimum-mean cycles of a de Bruijn graph. A dynamic program solves the exact optimum in O(4^B m²) time at bandwidth B. Contiguous blocks are never optimal.
- **Theorem 9.** An exact identity bounds the fold-mean design effect by O(1/g) for g independent clusters of comparable size.
- **General graphs.** Balanced max-cut is NP-hard. The paper uses spectral rounding plus certified local swaps, with semidefinite rounding giving a constant-factor guarantee.
- **Algorithm 1 (diagnostic).** Compute the max-cut design. Return it only if the predicted ratio ρ = V(F*)/V_rand gives a gain above τ = 0.02; otherwise return a random split balanced within clusters.
- **Inference (Prop. 10).** For a linear smoother, a Berry–Esseen-type bound holds uniformly over the selection rule when the design is chosen without the outcome noise, e.g. from an independent pilot.

## 3. Impact — potential & realized

**Measured (simulation; outcomes are synthetic).** The main study uses a cross-fitted ridge-polynomial DML on a 12-unit cycle over 16 periods, with direct (1) and spillover (0.6) effects, and enumerates all 462 balanced splits.
- **Ranking:** V_P orders Monte Carlo MSE with weighted rank correlation 0.87–0.98 at g=2.
- **Designed vs random:** the selected split (parity) lowers MSE by 4–43% against the expected random split, predicted within five percentage points. At φ=0.9 the direct-effect MSE ratio is 0.573 [0.526, 0.625]. At K=3 the chosen split is within 0.4% of the best of all 5,775.
- **Neighbour-keeping:** contiguous blocks are the costliest split in all six cells, 11–42% above random. Hop-one neighbour exclusion raised MSE by 67%. Whole clusters at random raised it by 10–125%.
- **Scaling:** at φ=0.9 the ridge gain decays more slowly than O(1/g) and is still 12% at g=32, where fold means gain 2%.
- **Graphs:** on six 34-unit graphs, including Zachary's karate club (a real topology with synthetic outcomes), the designed split beats all 20,000 sampled random splits on fold-mean plug-in variance. On karate the V_P split (50/78 edges cut) gives MSE 0.823 of random, against 2.359 for the fewest-cut-edges split (10/78).
- **Learners:** random forests transfer cleanly (parity MSE 0.606–0.961 of random). An overfitting graph network transfers only at φ=0.9. Separating neighbours did not trade variance for bias.
- **Robustness:** with wrong persistence, lag or spillover inputs, the split still beat random in 136 of 138 cells. With pilot-estimated inputs, MSE was 0.59–0.96 of random.
- **Coverage:** intervals using the Lemma-1 conditional variance cover 94.5–95.5% and are up to 25% shorter under the designed split. With estimated noise covariance they cover 93.4–98.8% and are up to 19% shorter. Design-free HAC and CR1 undercover under every split, down to 50% and 86%.

**Practice rules (author).** With few clusters (g ≤ 8) and moderate-to-strong interference, use a balanced max-cut refined by V_P. With many clusters and fold means, use a random split balanced within clusters. Default to K=3, or choose K jointly with the split. Avoid neighbour-keeping splits for DML variance. The author lists as future work evaluation on observed-outcome network or geo-experiment panels, and comparison with repeated cross-fitting.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Turns an unexamined default into an optimisation problem, and reverses the folk intuition

Asking "which valid split minimises variance?" is new: prior work stops at validity. The clean answer (a max-cut, not a min-cut) directly contradicts a widely copied habit from spatial CV. The cycle theory is elegant but narrow. The practical value lies in the diagnostic and the O(1/g) result: for most large-g industry panels a random within-cluster split is fine, but geo tests with a handful of markets can get double-digit precision gains for free. Caveats: everything is simulated, the covariance model is parametric, the strongest estimator results are on a 12-unit cycle, and comparison against repeated cross-fitting is missing. The author also discloses substantial AI assistance with proofs and experiments, verified with Rocq and Maxima checks.

### Similar / related work

- [**When Sample-Splitting Choices Matter in TMLE and AIPW: Cross-Fitting, Targeting, and Repetition**](2026-10-15-arxiv-tmle-aipw-sample-splitting-cross-fitting.md) (in this bank). Another look at how sample-splitting choices change the behaviour of cross-fitted estimators, there under i.i.d. units.
- [**On the Use of Cross-Fitting in Causal Machine Learning with Correlated Units**](https://arxiv.org/abs/2601.10899) (Balkus et al.). Shows that random as-if-independent splits stay valid under dependence. This paper builds on that validity result to optimise variance.
- [**Causal Clustering: Design of Cluster Experiments under Network Interference**](https://arxiv.org/abs/2310.14983) (Viviano et al.). Picks treatment clusters by a penalised minimum cut, the treatment-side counterpart of this fold-side maximum cut.

### Jargon buster

- **Cross-fitting** — fit nuisance models on some folds and evaluate the orthogonal score on the held-out fold, then rotate.
- **Same-fold mass** — total noise-covariance weight on pairs of units placed in the same fold; the design's only lever on variance here.
- **Balanced maximum cut** — split a weighted graph into equal-size parts that maximise the weight *between* parts.
- **Delayed network interference** — a neighbour's shock reaches a unit after a lag proportional to graph distance.
- **Fold-mean nuisance** — predict a row by the average of other folds' units in the same period; it reproduces pure period effects.
- **de Bruijn graph** — graph whose nodes are length-B label windows; closed walks on it enumerate periodic labellings of a ring.
