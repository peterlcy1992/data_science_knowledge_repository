---
id: arxiv-online-active-testing-unbiased-risk-streams
title: "Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams"
source: "arXiv (cs.AI / stat.ML) — Schmutz, Kadri & Artières (Aix-Marseille University, CNRS)"
url: "https://arxiv.org/abs/2612.05567"
published: "2026-12"
added: "2026-12-22"
category: statistical-modeling
tags: [active-testing, importance-sampling, model-monitoring, label-efficiency, unbiased-estimation, streaming, horvitz-thompson, surrogate-models, optimal-allocation, neurips-2026]
novelty: 3
sourced_via: "full-text fetch"
---

# Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams

**Source:** [arXiv (cs.AI / stat.ML) — Schmutz, Kadri & Artières (Aix-Marseille University, CNRS)](https://arxiv.org/abs/2612.05567) · Published 2026-12 · Added 2026-12-22
**Category:** Statistical Modeling · **Tags:** `active-testing`, `importance-sampling`, `model-monitoring`, `label-efficiency`, `unbiased-estimation`, `streaming`, `horvitz-thompson`, `surrogate-models`, `optimal-allocation`, `neurips-2026`

## TL;DR

You have a deployed model, a stream of unlabelled data and money for only a few labels. Which items should you label to estimate the model's error? Online Active Testing (OAT) decides on the spot, item by item, with a probability that is higher where a surrogate model expects large or uncertain loss. It then reweights by those probabilities so the estimate stays unbiased. The variance-minimizing rule turns out to be the square root of the expected *squared* loss, not the expected loss used in earlier work. On a molecular-simulation task, OAT needed about 35% of the labels that uniform sampling needed for the same accuracy, against about 20% for an oracle that knows the labels. The benefit over the older rule was not consistent. NeurIPS 2026 paper.

## 1. Business context

- **The need.** Deployed models need up-to-date performance estimates, yet "evaluation often assumes access to large labelled test sets, which is unrealistic when test labels are as costly as training labels".
- **The trap.** Labelling only the cases a model finds uncertain gives a biased picture. The authors note that querying only uncertain points inflates estimated test loss, and that such bias is far more harmful in evaluation than in training.
- **Why streaming is harder.** In a pool you can compare all candidates before choosing. In a stream you see one item, decide now, and may not be able to store what you skip. Fraud detection, clinical monitoring and manufacturing are cited examples.
- **Prior state.** Pool-based active testing is well studied. Stream-based work has mainly addressed model selection, not estimating one model's risk.

## 2. Technical details

**Estimator.** For each arriving x_t, choose a labelling probability β_t using only past information, flip a coin, and if selected observe the loss. The risk estimate is the average over all T items seen of (selected / β_t) × loss.

**Properties**
- *Unbiased* for any adaptive rule, as long as every item with non-zero loss has a positive chance of selection.
- *Consistent*, with a deviation bound, if losses are bounded and probabilities stay above a floor.
- *Variance* is the ordinary sampling variance plus a term for labelling only some items, which grows as (1 − β)/β × loss².
- *Stopping rule matters.* Unbiasedness holds when you stop after a fixed number of items *seen*. Stopping once a label quota is filled generally breaks it.

**Optimal rule (Theorem 4).** Label with probability proportional to √E[loss² | x]. Since E[loss²] is the variance of the loss plus its squared mean, the rule favours items with large expected loss *or* an uncertain loss. For squared error, the formula involves the surrogate's bias, variance, skewness and kurtosis.

**In practice**
- E[loss² | x] is unknown, so a *surrogate* model of y given x supplies it. The authors use a different model family from the one being tested, such as a Gaussian process or random forest on the deep model's hidden features.
- The normalizing constant depends on future data and is estimated on the fly. Early on, the method behaves like uniform sampling.
- A poor surrogate or constant costs precision, not validity: the estimate stays unbiased because the actual probabilities are used in the weights.

## 3. Impact — potential & realized

**Realized (benchmarks; no production deployment)**
- **Synthetic regression and classification.** OAT stayed unbiased with lower variance than uniform sampling in every setting shown, approaching the oracle.
- **Molecular energies (MELTS fulvene data, ANI model, budget of 200 labels).** About 35% of the labels matched uniform sampling's accuracy; the oracle needed about 20%. Each label is an expensive quantum-chemistry calculation.
- **Images.** Gains are also reported for a cell-counting CNN (200 labels) and a ResNet-18 on FashionMNIST (1,000 labels).
- **Overconfident surrogate.** On FashionMNIST with an overconfident surrogate, the older expected-loss rule could do *worse than uniform*, while the second-moment rule still improved on it.

**Limits the authors state**
- The advantage of the second-moment rule over the expected-loss rule "is not consistent".
- Each sampling plan is optimized for one loss, so accuracy and calibration cannot both be targeted.
- Data are assumed i.i.d.; drifting streams are left for future work.
- Results use the median squared error across runs, chosen to limit the influence of occasional streams with unusually large errors.

**Potential.** Continuous quality monitoring where labels need an expert, a lab or an expensive computation.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Horvitz–Thompson sampling for model monitoring, with a better rule for which items to label

**What is new.** The estimator is Horvitz–Thompson with Poisson sampling, and "sample in proportion to the root mean squared outcome" is familiar from survey sampling. What the paper adds is a clean statement for the streaming, no-storage case, closed forms for common losses, and evidence that the choice of moment matters when the surrogate is overconfident. Solid, not surprising: 3.

**Where a data scientist would use it.** Weekly human review of an LLM classifier, content-moderation audits, fraud-model precision checks. Most teams either label at random, which wastes budget, or label the uncertain cases, which gives a biased number. This is the simple third option: record the probability with which you picked each item, and divide by it.

**What I would change before shipping**
- *Put a floor on β.* One unexpected error on an item sampled at 0.1% gets a weight of 1,000. The consistency result needs a floor, and the median-error metric hides exactly this risk.
- *Report an interval.* The paper focuses on point accuracy. A monitoring dashboard needs a variance estimate too.
- *Combine it with predictions.* Prediction-powered or model-assisted estimators can use the surrogate a second time, to correct the estimate as well as to choose the sample.
- *Do not reuse this for drift alarms as is*, since the theory is for an i.i.d. stream.

### Similar / related work

- [**How to Fit Predictive Models for Design-Based Inference under Complex Sampling**](2026-12-21-arxiv-predictive-models-design-based-inference-complex-sampling.md) (in this bank) — the other half of the problem: how to use model scores in the estimate once the audit sample is drawn
- [**How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments**](2026-12-08-pinterest-ml-surrogate-prevalence-ab-experiments.md) (in this bank) — production safety measurement using ML labels as surrogates
- [**Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs**](2026-12-17-arxiv-discordance-retrieval-sparse-llm-evaluation.md) (in this bank) — also picks which examples to label, for comparing LLMs
- [**Prediction-Powered LLM Ranking with Adaptively Collected Human Feedback**](2026-11-11-arxiv-pp-rank-prediction-powered-llm-ranking-adaptive-feedback.md) (in this bank) — adaptive human labelling combined with prediction-powered inference
- [**Active Testing: Sample-Efficient Model Evaluation**](https://arxiv.org/abs/2103.05331) — Kossen et al. (2021), the pool-based method whose expected-loss rule this paper modifies

### Jargon buster

- **Active testing** — Choosing which test examples to label so model performance can be estimated with fewer labels.
- **Importance sampling** — Sampling some items more often than others and reweighting so the answer is still right on average.
- **Unbiased estimator** — One that is correct on average over repeated sampling, though any single estimate can be off.
- **Surrogate model** — A cheap stand-in that guesses the unknown label, used here to decide what is worth labelling.
- **Second moment** — The average of the squared value; it is large when a quantity is big or variable.
- **Horvitz–Thompson estimator** — The survey-statistics rule of weighting each sampled unit by one over its chance of selection.
