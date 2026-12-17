---
id: arxiv-sera-sparse-covariate-adjustments-multiple-testing
title: "Learning Sparse Covariate Adjustments for Fast and Interpretable Multiple Testing"
source: "arXiv (stat.ME) — SongEun Kim & Junyong Park (Seoul National University)"
url: "https://arxiv.org/abs/2612.21098"
published: "2026-12"
added: "2026-12-17"
category: statistical-modeling
tags: [multiple-testing, false-discovery-rate, covariate-adaptive-testing, adapt, selective-seqstep, group-lasso, local-fdr, interpretability, genomics, masking]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.AP listing (backlog stub)"
---

# Learning Sparse Covariate Adjustments for Fast and Interpretable Multiple Testing

**Source:** [arXiv (stat.ME) — Kim & Park](https://arxiv.org/abs/2612.21098) · Published 2026-12 · Added 2026-12-17
**Category:** Statistical Modeling · **Tags:** `multiple-testing`, `false-discovery-rate`, `covariate-adaptive-testing`, `adapt`, `selective-seqstep`, `group-lasso`, `local-fdr`, `interpretability`, `genomics`, `masking`

## TL;DR

When you test thousands of hypotheses, side information (covariates) can tell you which ones are more likely to be real. Methods like AdaPT use it but refit models many times, and the final rule is hard to explain. SERA (Sparse Evidence Ranking and Adjustment) fits one sparse model, using only "folded" p-values, to score each hypothesis as "p-value evidence + covariate adjustment". It then calibrates that fixed ranking with Selective SeqStep+, which controls the false discovery rate (FDR) in finite samples. In a 100-covariate simulation it picked the two true covariates in every run and had the highest power of the methods compared. It also ran several times faster than AdaPT with ten refits.

## 1. Business context

- **The problem.** Large-scale testing often comes with many candidate covariates per hypothesis: genomic annotations, gene expression, molecular descriptors. Only some are informative. The paper says "it is often unclear which covariates shape the rejection rule, and iterative threshold learning is computationally demanding."
- **Prior state.**
  - **FDR regression** models how the signal probability varies with covariates.
  - **IHW** learns hypothesis weights for weighted Benjamini–Hochberg. Its standard implementation takes a single covariate.
  - **AdaFDR** fits a mixture model and optimizes a threshold. The paper uses its fast variant.
  - **AdaPT** shrinks a covariate-dependent threshold step by step and may refit a model at each step. Because thresholds only shrink, "the covariate dependence of the final rule reflects this sequence of models". There is no single readable rule.
- **The bet.** Fit the covariate effect once, keep it sparse, and put the chosen covariates straight into the final score. Calibration then needs "no refitting or sample splitting".
- **Why DS teams care.** The same shape of problem shows up outside genomics: many metrics or segments tested at once, each with metadata such as sample size, prior effect history or category. SERA's output is a short list of covariates with coefficients that say how each one shifts the evidence.

## 2. Technical details

**Evidence decomposition.** Under a conditional two-groups model, the posterior log-odds that hypothesis i is non-null is
E(p, x) = logit π₁(x) + log f₁(p | x).
SERA splits it into:
- a **reference** E₀(p): the log-odds given the p-value alone, and
- a **covariate adjustment** Δ(p, x) = E(p, x) − E₀(p). It is zero for a covariate that is uninformative in both signal probability and signal strength.

**Default adjustment form.** Δ(p, x) = g_β(x) + {κ + k_γ(x)}·log p.
- β_j shifts the prior odds the same way at every p.
- γ_j lets the covariate effect change with p. A negative γ_j means larger x_j makes small p-values count for more.
- A unit increase in x_j multiplies the posterior odds by e^{β_j}·p^{γ_j}. That is the interpretability claim.

**Fitting (Algorithm 1).**
1. **Fold** each p-value: M_i = min(P_i, 1 − P_i). This keeps how extreme it is and hides which tail it is in, following AdaPT's masking idea.
2. **Fit the reference** E₀ by maximum likelihood on the folded p-values. The experiments use a Beta(a, 1) alternative.
3. **Fit the sparse adjustment** by minimizing the negative folded log-likelihood plus a group-Lasso penalty. Each covariate's (β_j, γ_j) is one group, so a covariate enters or leaves as a whole. "Prior" covariates (for example, power-related ones) can be kept in every support.
4. **Select** a support along the path with a folded BIC and refit without penalty, "so the selected coefficients carry no shrinkage".
5. **Score and rank** each hypothesis by the fitted log-odds that its p-value is in the lower tail, not the mirror.

**Calibration with Selective SeqStep+.** Walk down the fixed ranking. At each prefix k, count R_k (p < 1/2) and D_k (p ≥ 1/2). Stop at the largest k with (1 + D_k)/max(R_k, 1) ≤ α and reject the p < 1/2 hypotheses in that prefix. The direction bits were never used for ranking, so the setup is like the knockoff filter.

**Guarantee (Proposition 1).** FDR ≤ α in finite samples if (i) the ranking uses only folded p-values, covariates and independent randomness, and (ii) Assumption 1 holds: null p-values are conditionally independent and "mirror-conservative". The guarantee "holds for any working model". The model only affects power.

## 3. Impact — potential & realized

**Simulation (the 100-covariate setup of Lei & Fithian's AdaPT paper).** Covariates are uniform. Only x₁ and x₂ affect the signal probability and strength.

| Setting | Avg signal share π̄₁ | Hypotheses m |
|---|---|---|
| S1 | 0.30 | 30,000 |
| S2 | 0.05 | 30,000 |
| S3 | 0.30 | 10,000 |

- **FDR and power.** "All methods control the FDR." SERA had the highest power in all three settings. That includes AdaPT-glm given only the two true covariates (oracle). The gain was small in S1 and largest with sparse signals (S2) or fewer hypotheses (S3).
- **Where the gains come from (S2, α = 0.10, one seed).** Compared with the p-value-only ordering, SERA added 119 rejections (88.2% non-null) and dropped 18 (38.9% non-null). Net true discoveries gained: **+98 for SERA, +39 for AdaPT-glmnet, −2 for AdaPT-glm**.
- **Covariate selection and speed (Table 3).**

| Method | Picks both true covariates | Time S1 / S2 / S3 (s) |
|---|---|---|
| SERA | 100% of seeds; noise rate 0.00 / 0.04 / 0.02 | 86.79 / 70.33 / 30.51 |
| AdaPT-glm, 10 fits | uses all 100 | 458.93* / 480.69* / 147.82* |
| AdaPT-glmnet | not applicable | 1683.62* (S2) |
| FDR regression | uses all 100 | 1492.20* (S2) |
| AdaFDR-Fast | uses all 100 | 7.72 / 8.05 / 8.28 |

\*Single seed; SERA and AdaFDR-Fast times are means over 50 seeds. The authors note that some single-seed entries "will be replaced by averages over replications in a revised version." AdaFDR-Fast was faster than SERA but keeps all 100 covariates.

**Real data: rejections (Table 4).**

| Data (m, candidate covariates d) | α | BH | p-only | SERA | AdaPT-glm | AdaPT-glmnet |
|---|---|---|---|---|---|---|
| Chromosome 3 variants (71,994; 16) | 0.05 | 49 | 68 | **425** | 242 | 242 |
| | 0.10 | 57 | 125 | **944** | 907 | 842 |
| | 0.20 | 193 | 623 | **1910** | 1819 | 1540 |
| ExWAS height genes (17,604; 37) | 0.10 | 646 | 655 | **773** | 760 | 751 |
| | 0.20 | 1040 | 1175 | 1207 | **1255** | 1210 |
| DepMap CRISPR (16,767; 37) | 0.10 | 2119 | **3080** | 2881 | 3000 | 2976 |
| Tox21 p53 (7,912; 152) | 0.10 | 1766 | 2221 | 2274 | 2273 | **2292** |

- **Mixed picture, honestly reported.** SERA wins clearly on chromosome 3. The adaptive methods are similar on ExWAS. On DepMap and Tox21 SERA "stays close to the p-only procedure", and the AdaPT variants "make somewhat more rejections at several levels". On DepMap at α = 0.10 the p-only procedure made the most rejections.
- **Speed.** "SERA completes in less time than the AdaPT variants on every dataset."
- **Interpretability (Table 5).** The selected covariates are short lists with odds ratios (10th → 90th percentile, at p = 10⁻³):
  - Chromosome 3: minor-allele frequency (prior covariate, OR 33.8) and an intronic annotation whose presence and magnitude enter with opposite signs.
  - DepMap: lower LOEUF (stronger loss-of-function constraint) raises the evidence (OR 0.53 as LOEUF moves from its 10th to 90th percentile).
  - ExWAS: aorta expression raises the evidence given coding-sequence length.
  - Tox21: 8 of 152 descriptors, with odds ratios between 0.47 and 1.82.
- **Stated limits.** The coefficients "are conditional contributions to this score rather than standalone tests or causal effects". FDR control needs independent nulls, so linkage disequilibrium and co-regulated genes are future work. Mirror calibration needs "both tails to be recorded at comparable resolution".

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a clean "fit once, then calibrate" recombination of masking and Selective SeqStep+, whose main selling point is a readable rule

**What is new.** The parts are known: AdaPT's p-value masking, Selective SeqStep+ from the knockoff paper, group Lasso, and BIC. The contribution is putting them together so the ordering is fit once on folded p-values and then frozen. The FDR proof then follows almost directly from Li et al.'s result. The evidence decomposition (reference + adjustment, with e^{β}·p^{γ} odds multipliers) is the part a practitioner will value. It gives a covariate story you can show to a domain expert.

**What to watch.** The power gains depend on how informative the covariates are. On two of four real datasets SERA was no better than ignoring covariates. Several comparison numbers come from a single seed. AdaPT was run with ten refits, so the speed comparison depends on that setting. The independence assumption is strong for many real settings.

**Relevance for industry DS.** Experimentation platforms that test many metrics or segments could use a SERA-like step. Rank hypotheses using metadata (metric family, historical hit rate, power), fix that ranking without looking at test directions, then calibrate. The output says which metadata mattered. That is easier to defend than a black-box weighting. Note that mirror calibration needs p-values from both tails, which one-sided pipelines may not store.

### Similar / related work

- [**Why the Benjamini–Hochberg procedure tolerates correlated noise, and when it does not**](2026-11-30-arxiv-benjamini-hochberg-correlated-noise.md) (in this bank) — studies dependence among nulls, the assumption SERA leaves to future work.
- [**Moving-Window FDP-Guided Adaptive Online Multiple Testing**](2026-12-15-arxiv-moving-window-fdp-online-multiple-testing.md) (in this bank) — another adaptive FDR procedure, for the online setting with feedback.
- [**Multiple comparisons: More comparisons, more problems**](2026-10-01-statsig-multiple-comparisons-more-problems.md) (in this bank) — practitioner view of FDR control on an experimentation platform.
- **Lei & Fithian (2018), "AdaPT: an interactive procedure for multiple testing with side information"** — the main baseline and the source of the masking idea and simulation design.
- **Barber & Candès (2015), "Controlling the false discovery rate via knockoffs"** — introduces Selective SeqStep+, which SERA uses for calibration.
- [**AdaPT-GMM: powerful and robust covariate-assisted multiple testing**](https://arxiv.org/abs/2106.15812) — Chao & Fithian (2021), generalized masking functions the authors list as an extension.
- **Ignatiadis et al. (2016); Ignatiadis & Huber (2021)** — IHW, covariate-weighted Benjamini–Hochberg.

### Jargon buster

- **False discovery rate (FDR)** — The expected share of false positives among the hypotheses you reject.
- **Covariate-adaptive multiple testing** — Using side information about each hypothesis to give promising ones a looser threshold, while still controlling the FDR overall.
- **Local FDR / posterior log-odds** — The probability that a single hypothesis is null given its p-value (and covariates). SERA's score is built from the log-odds of the opposite event.
- **Folded p-value / masking** — Replacing p with min(p, 1 − p). You can still see how extreme it is, but not which tail it fell in. The hidden tail is then used for calibration.
- **Mirror-conservative** — A null p-value is at least as likely to land in [1 − b, 1 − a] as in [a, b]. This lets the count of large p-values estimate the false discoveries among small ones.
- **Selective SeqStep+** — A stopping rule along a fixed ranking. It finds the longest prefix where (1 + count of p ≥ ½) / (count of p < ½) is at most α.
- **Group Lasso** — A penalty that keeps or drops a block of coefficients together, here both terms of one covariate.
