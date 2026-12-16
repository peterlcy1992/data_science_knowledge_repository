---
id: arxiv-gapcc-stratified-prevalence-counts
title: "Estimating counts and their uncertainty with generalized adjusted probabilistic classify and count"
source: "arXiv (stat.ME) — Baumgartner, Roach, …, Hood, Tarczy-Hornoch & Hadlock (Institute for Systems Biology; Phenome Health; Buck Institute; University of Washington)"
url: "https://arxiv.org/abs/2612.23455"
published: "2026-12"
added: "2026-12-16"
category: statistical-modeling
tags: [quantification, prevalence-estimation, label-shift, prior-probability-shift, covariate-shift, classify-and-count, apcc, calibration, confidence-intervals, risk-stratification, healthcare]
novelty: 3
sourced_via: "full-text fetch"
---

# Estimating counts and their uncertainty with generalized adjusted probabilistic classify and count

**Source:** [arXiv (stat.ME) — Baumgartner et al., Institute for Systems Biology / Phenome Health / Buck Institute / UW](https://arxiv.org/abs/2612.23455) · Published 2026-12 · Added 2026-12-16
**Category:** Statistical Modeling · **Tags:** `quantification`, `prevalence-estimation`, `label-shift`, `prior-probability-shift`, `covariate-shift`, `classify-and-count`, `apcc`, `calibration`, `confidence-intervals`, `risk-stratification`, `healthcare`

## TL;DR

Quantifiers such as APCC and its variance-optimised form APCCv estimate one population-level prevalence under label shift. They cannot say how many cases sit in, say, the top-risk decile. GAPCC bins the classifier's score range, estimates a local prevalence per bin as a function of the global prevalence, and gives every item an adjusted probability. It then rescales these so they sum to the APCCv total. In a simulated rural diabetes deployment (30% → 8% prevalence), GAPCC estimated 1,193 cases in the top decile against a true 1,176 (95% CI coverage 96.5%). Baselines were off by 853–1,743 cases, a 7.6× to 15.4× RMSE reduction.

## 1. Business context

- **The problem.** Many operational decisions are *count* decisions: how many outreach slots, screening kits or inspection crews to plan for. The paper's examples are cancerous cells in tissue, screening outreach for patients at high risk of undiagnosed chronic disease, and risk-enriched sampling for defects on an assembly line.
- **Why existing tools fall short.**
  - **Summing raw probabilities (PCC)** is biased once the deployment prevalence differs from the development prevalence (prior-probability shift).
  - **APCC/APCCv** correct the *global* prevalence, but "applying that global prevalence to a specific stratum forces every subgroup to share the population average".
  - **Point estimates** are often all a method returns, though planning needs an interval.
- **The motivating case.** A health system with outreach capacity only for its highest-risk patients needs the count *in that subset*, with a confidence interval.

## 2. Technical details

**Framework.** Each item's outcome is a Bernoulli trial, so the count follows a Poisson-Binomial distribution with mean Σpᵢ (the PCC estimate) and variance Σpᵢ(1 − pᵢ). GAPCC's job is to replace the raw pᵢ with probabilities corrected for imperfect model performance under prior shift.

**Calibration stage (labels needed only here).** The classifier is trained, then frozen, and scored on a labelled calibration/test set disjoint from training.
- **Threshold:** a threshold t* is tuned so that classify-and-count equals PCC on that set.
- **Bins:** the score range [0, 1] is split by recursive binary segmentation using that threshold criterion. Each split is accepted by a binomial likelihood-ratio test against a label-permutation null (stop if p ≥ 0.05). The extreme bins are further split by quantiles of the minority class.
- **Local prevalence per bin:** α⁽ᵏ⁾ = απ₁⁽ᵏ⁾ / (απ₁⁽ᵏ⁾ + (1 − α)π₀⁽ᵏ⁾), where π₁⁽ᵏ⁾ and π₀⁽ᵏ⁾ are the shares of positives and negatives falling in bin k. This is stored as a function of the unknown global prevalence α.

**Deployment stage (no labels).**
1. Estimate the global prevalence α̂ from all target scores using APCCv (Tasche's variance-minimising estimator within the ratio family).
2. Evaluate each bin's local prevalence at α̂.
3. Combine it with the bin's confusion matrix to get an adjusted probability qᵢ for each item. The paper describes this as a column-normalised confusion-matrix correction, interpreted as an L₁ rotation.
4. **Anchoring:** rescale the qᵢ so that Σqᵢ = Nα̂. The population total therefore reproduces APCCv exactly, while subset sums differ.

**Uncertainty.** The interval variance is decomposed into three parts and carried by a negative binomial:
- V_alea: binomial count noise.
- V_deploy: error in estimating the global prevalence.
- V_cal: the finite calibration sample.

The default count distribution is a negative binomial on this full decomposition. The Poisson and Poisson-Binomial forms are also available, but they condition on fixed qᵢ.

**Covariate-shift variant (not the default).** The stored per-bin calibration prevalences can be reweighted by the target's bin occupancies: α̂ = Σₖ w⁽ᵏ⁾ α_cal⁽ᵏ⁾. This uses only calibration labels and target scores.

**Code.** Implemented in the authors' Quantification Optimization Pipeline (QuOP) at github.com/Hadlock-Lab/GAPCC, under a separate ISB noncommercial research software license.

## 3. Impact — potential & realized

**Exp. 1 — synthetic Gaussian mixtures.**
- **Design:** 6,000 replicates over 30 prevalence cells; HistGradientBoosting classifier; 20k calibration and 10k evaluation samples per replicate.
- **Accuracy:** mean signed error −0.3 cases on counts of order 10³.
- **Interval coverage (nominal 95%):** negative binomial 92.5%, Poisson 64.0%, Poisson-Binomial 49.5%.
- **Where the variance comes from:** calibration sample 46.6%, global-prevalence estimation 36.3%, binomial noise 17.1%.
- **Failure mode:** in 129 replicates (2.15%), all at evaluation prevalence 0.01, every adjusted probability collapsed to about zero. This happened more often at high calibration prevalence (up to 25.5%). Excluding those runs, coverage is 94.5%.

**Exp. 2 — CDC Diabetes Health Indicators (UCI, 253,680 records).**
- **Design:** XGBoost classifier; 7,000 replicates over 35 cells.
- **Anchoring:** anchored GAPCC matched APCCv to within 10⁻¹² percentage points. Its population accuracy is inherited, not independent.
- **Population MAE:** APCC 0.959 pp vs APCCv/GAPCC 0.831 pp; APCCv was better in 30 of 35 cells. In the most shifted cell (0.05 → 0.50) the errors were 3.05 vs 1.69 pp.
- **Negative estimates:** APCC and APCCv returned negative prevalences in 169 and 151 replicates, at evaluation prevalence ≤ 0.03. None of GAPCC's 112 million per-item estimates left [0, 1].

**Exp. 3 — risk-stratified counts, simulated rural deployment.**
- **Design:** model built at 30% prevalence, deployed on 40,000 patients at 8% (3,200 cases); 200 replicates.

| Top-risk decile (true mean 1,176) | Estimate | RMSE |
|---|---|---|
| GAPCC | 1,193 (mean 95% CI 956–1,455; coverage 96.5%) | 113 |
| Sum of raw probabilities (PCC) | 2,918 | 1,743 |
| Single-cell Bayes correction | 2,710 | 1,535 |
| APCCv × decile size | 323 | 853 |

- **Coverage by decile:** 94.8% pooled over deciles 6–10, but 63.3% over deciles 1–5 and 17.5% in the lowest decile (true count about 8.6). This comes from a small positive bias of roughly 10–20 cases. The authors recommend omitting intervals when the estimated count is below 100.
- **Analytic vs bootstrap interval:** the analytic interval was 11% narrower than a percentile bootstrap, with comparable coverage (94.4% vs 95.6%), and about 100× faster to compute.

**Exp. 4 — covariate shift (score-tilted resampling, 105 replicates).**
- **Ratio estimators:** APCCv (and therefore anchored GAPCC) degraded to a pooled 10.0 pp MAE, and 21.0 pp at the largest tilt.
- **Reweighted variant:** the per-bin reweighted rule stayed at 0.58 pp MAE, 17× better than APCCv.
- **Caveats stated by the authors:** this rule is a manual, non-default option, and the experiment is a demonstration rather than a systematic study.

**Stated limitations.**
- **Thin calibration data:** GAPCC needs enough calibration cases of each class in every bin. With fewer than 5,000 calibration negatives it was sometimes less precise than APCC, up to 2× its MAE in the most extreme condition tested.
- **When PCC wins:** a well-calibrated model with small or no shift can favour plain PCC.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a sensible, well-tested bridge from "one prevalence" to "counts per risk tier, with intervals"

**What is new.** Each ingredient is known: bin-wise Bayes prior correction, APCCv, Poisson-Binomial counts. The useful contribution is assembling them so that subset counts sum exactly to a trusted global estimate. The variance decomposition is honest about where uncertainty actually lives: mostly the calibration set, not the counting. The paper is also refreshingly candid about failure modes, including zero-collapse at 1% prevalence, poor small-subset coverage and the thin-calibration regime.

**Relevance to industry DS.** It maps almost one-to-one onto how platforms size work from model scores: "how many fraudulent accounts in the top score band", "how many policy violations will reviewers find in bucket k". Pinterest's score-bucket-to-prevalence table (below) is essentially the no-shift special case. GAPCC adds the prior-shift correction and intervals.

**What practitioners should watch.**
- **Calibration sample size** dominates the interval, so invest labelling budget there.
- **The default assumes pure prior shift.** The covariate-shift variant is the one to reach for when the feature mix moves, but it is not automatic yet.
- **Licensing:** the code is under a noncommercial license, which matters for industry adoption.

### Similar / related work

- [**How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments**](2026-12-08-pinterest-ml-surrogate-prevalence-ab-experiments.md) (in this bank) — score-bucket calibration tables for segment-level prevalence in production.
- [**Which Loans, Not How Many: Exactly Level-Invariant, Anytime-Valid Monitoring of Deployed Risk Models**](2026-11-24-arxiv-level-invariant-anytime-valid-risk-model-monitoring.md) (in this bank) — the complementary separation of "how many" from "which ones" when monitoring risk models.
- [**Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing**](2026-11-24-arxiv-transport-safe-llm-agent-evaluation-judge-error.md) (in this bank) — warns that a single sensitivity/specificity correction fails when error depends on the inputs, the same flaw GAPCC's per-bin correction addresses.
- [**Bayesian quantification with black-box estimators**](https://arxiv.org/abs/2302.09159) — Ziegler & Czyż (TMLR 2024), credible intervals on the global prevalence vector, cited as the closest Bayesian treatment.
- [**Detecting and Correcting for Label Shift with Black Box Predictors**](https://arxiv.org/abs/1802.03916) — Lipton, Wang & Smola (2018), the black-box shift estimator in the same confusion-matrix family.

### Jargon buster

- **Quantification** — Estimating how many items in a set belong to a class (a count or prevalence), rather than labelling each item.
- **Prior-probability (label) shift** — The class balance changes between development and deployment while the score distribution within each class stays the same.
- **(A)PCC** — Probabilistic classify-and-count sums predicted probabilities; the *adjusted* version corrects that sum using true- and false-positive rates measured on labelled calibration data.
- **Poisson-Binomial distribution** — The distribution of the number of successes across independent trials that each have their own success probability.
- **Anchoring** — Rescaling GAPCC's per-item probabilities so their total equals the APCCv population estimate, keeping subset counts consistent with the global count.
