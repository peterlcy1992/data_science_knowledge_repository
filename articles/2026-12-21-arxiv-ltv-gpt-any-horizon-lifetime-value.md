---
id: arxiv-ltv-gpt-any-horizon-lifetime-value
title: "LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction"
source: "arXiv (cs.IR) — Li et al. (Alibaba Taobao & Tmall Group; MBZUAI)"
url: "https://arxiv.org/abs/2612.11153"
published: "2026-12"
added: "2026-12-21"
category: product-analytics
tags: [customer-lifetime-value, ltv-prediction, multi-horizon, generative-forecasting, autoregressive-transformer, ordinal-regression, zero-inflated, exposure-bias, reinforcement-learning, proper-scoring-rules, e-commerce, alibaba]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv listing (backlog stub)"
---

# LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction

**Source:** [arXiv (cs.IR) — Li et al. (Alibaba Taobao & Tmall Group; MBZUAI)](https://arxiv.org/abs/2612.11153) · Published 2026-12 · Added 2026-12-21
**Category:** Product Analytics & Metrics · **Tags:** `customer-lifetime-value`, `ltv-prediction`, `multi-horizon`, `generative-forecasting`, `autoregressive-transformer`, `ordinal-regression`, `zero-inflated`, `exposure-bias`, `reinforcement-learning`, `proper-scoring-rules`, `e-commerce`, `alibaba`

## TL;DR

Most LTV models regress cumulative value at a fixed horizon (7 or 30 days), usually with one model or head per horizon. Those estimates need not be consistent with each other. LTV-GPT, from Alibaba's Taobao & Tmall Group with an MBZUAI co-affiliation, instead generates each user's future value trajectory token by token with a small decoder-only Transformer. Summing a prefix of the trajectory gives LTV at any horizon up to the 30-day window. Three additions make this work on zero-inflated, long-tailed spend: ordinal "order-preserving" value tokens with an in-bin offset, an RL fine-tuning stage (DARL) whose reward scores zero/non-zero and positive amount separately, and generation in 3-day blocks (AVG). On the Kaggle Acquire Valued Shoppers data and two anonymized Taobao cohorts (4.3M and 100k users), it "accurately matches aggregate LTV" and gives "the best overall balance" of user-level accuracy and ranking against 13 baselines. It does not win every metric. All results are offline; the paper reports no deployment or online A/B test. The paper is accepted at WSDM '27.

## 1. Business context

- **What LTV is used for.** The authors say LTV estimates "support user segmentation, advertising, and resource allocation" on e-commerce and online-service platforms.
- **The metric.** User i's H-day LTV is the sum of observed daily value over the next H days: ℓ_i(H) = Σ_{t=1..H} y_i^t, with y ≥ 0. The data are daily user-level value, and missing transactions count as zero.
- **Why it is hard.** Daily value is "zero-inflated and long-tailed: most user-day pairs have no purchase, whereas a small fraction contribute disproportionately large amounts." Zero-value ratios are 83.56% (Kaggle), 82.10% (Industrial1) and 35.13% (Industrial2).
- **The problem with endpoint models.** The standard approach is "discriminative, endpoint-based": features from before a cutoff → regress cumulative value at a predefined horizon. Several horizons usually mean a separate predictor or head per horizon. So "each new horizon requires additional training and maintenance, and independently produced estimates need not remain cumulatively consistent across horizons." For example, a 14-day estimate can come out above a 30-day one.
- **The proposal.** Model the daily value trajectory instead. Then one model answers any horizon inside the configured window T. The authors define "any-horizon" narrowly as "within-window queryability", not extrapolation beyond T.

## 2. Technical details

**Backbone.** A causal Transformer following TimesFM. User context (embedded categorical plus normalized numeric fields) is projected into one context token, followed by ⟨SOS⟩ and future value tokens, all in one causal sequence with no encoder or cross-attention. Default size is 3.4M parameters, 10 bins, T = 30.

**1. Order-preserving tokenization (OPT).** Positive values are binned by training quantiles, with B_0 = {0} and an open top bin.
- The head predicts continuation logits. The exceedance probabilities S_k = Pr(Y > b_k) = Π_{j≤k} σ(a_j) are monotone by construction, and bin probabilities are p_k = S_{k−1} − S_k (a CORN-style ordinal head).
- Loss: binary cross-entropy on every boundary, so "errors spanning more bins are penalized across more thresholds", plus a squared-error offset loss on the position inside the true bin. The open tail predicts an uncapped, scaled excess through a softplus.
- Point estimate: ŷ = Σ_k p_k μ_k, where μ_k is the offset-corrected bin value. The authors call this "greedy-context expectation decoding": the argmax token feeds the next step, and the expectation gives the money estimate. They note it "is neither a policy sample nor an expectation under the full autoregressive distribution."
- Under oracle heads the expectation equals E[Y | state]. The authors state these "are sufficient oracle conditions, not guarantees of finite-sample training."

**2. Distribution-Aware RL (DARL)** targets exposure bias: training conditions on true prefixes, inference on the model's own. The zero-inflated, long-tailed data amplify the resulting error.
- Starting from the supervised model, J = 8 full trajectories are sampled per user on "a later labeled pre-test window" (the latest training window, not validation or test).
- The reward uses a hurdle split of horizon-H value. An occurrence score (a Brier-type score on whether LTV is zero) is added to λ × a conditional fractional energy score on positive amounts (q = 0.5, scaled by the training mean positive LTV). Each trajectory gets leave-one-out credit.
- Advantages are averaged over the horizons each action affects (D7/D14/D30 weighted equally) and optimized with clipped PPO (ε = 0.2).
- The authors show the ideal population score is strictly proper for both hurdle components. They say this "justifies the ideal population score, not finite-J optimization or the deterministic deployed predictor."

**3. Aggregated Value Generation (AVG).** The model generates totals over L-day blocks instead of daily values, so a purchase shifted within a block leaves the training target unchanged. With L = 3 and T = 30, D30 needs 10 decoding steps instead of 30.
- For queries ending inside a block, a temporal disaggregation head (2.1% of parameters) splits the block total across days with a softmax over calendar and user covariates. It preserves the block total, is trained after the generator and is frozen during DARL.

**Evaluation protocol (the DS core).**
- **Data.** 308,217 Kaggle users (158M records), Industrial1 with 4.3M Taobao users (3.50B records, 12 training anchors → 51.6M training windows), and Industrial2 with 100,000 users (81.7M records, sliding windows). Each user has 365 days of context and a 30-day test window; D7/D14/D30 are its prefixes. Splits are chronological and non-overlapping, and bins, scaling and features are fit on training data only.
- **Metrics.** All computed over all test users including zero-LTV ones.
  - **|PCOC − 1|**: predicted total ÷ observed total, as a deviation from 1 (aggregate calibration).
  - **NRMSE, NMAE**: original-scale RMSE/MAE ÷ the observed mean.
  - **Norm-Gini**: prediction-ordered Gini ÷ ideal Gini.
  - **Spearman ρ**.
  - Three seeds; two-sided paired t-tests (p < 0.05) against the strongest baseline per setting.
- **Baselines (13).** Per-horizon endpoint models: XGBoost, Two-stage, CORAL, ZILN, MDME, MDAN, ExpLTV, OptDist, CC-OR-Net. Generative regression: GR, GoR. Time-series foundation models fine-tuned once per dataset with daily forecasts summed: Timer (84M) and TimesFM (500M). Hyperparameters were chosen on validation only.

## 3. Impact — potential & realized

**Realized (offline only).** All results are offline backtests on one public and two anonymized Taobao datasets. There is no online A/B test, deployment or business-outcome number in the paper.

D30 results from Table 2 (LTV-GPT vs the best competing baseline on each metric):

| D30 | \|PCOC−1\| ↓ | NRMSE ↓ | NMAE ↓ | Norm-Gini ↑ | Spearman ↑ |
|---|---|---|---|---|---|
| Kaggle | 0.091 (best: CC-OR-Net 0.039) | 6.40 (best: TimesFM 6.07) | **0.367** (Timer 0.383) | **0.859** (OptDist 0.856) | **0.771** (OptDist 0.769) |
| Industrial1 (4.3M) | **0.015** (OptDist 0.031) | **1.674** (ZILN 1.798) | **0.505** (MDME 0.510) | **0.952** (several 0.950) | 0.917 (best: GR 0.921) |
| Industrial2 (100k) | **0.006** (GoR 0.010) | **0.870** (OptDist 0.903) | **0.470** (OptDist 0.482) | **0.766** (GoR 0.760) | **0.742** (GoR 0.740) |

- **Not a clean sweep.** On Kaggle, TimesFM has lower NRMSE at all three horizons (3.24/3.80/6.07 vs 3.46/3.85/6.40), but much worse calibration (|PCOC−1| ≈ 0.71–0.72) and ranking. Two-stage is better calibrated at D7 (0.006 vs 0.009), CORAL has higher D7 Spearman (0.572 vs 0.569), MDAN has higher Industrial1 D7 Spearman (0.835 vs 0.830), and MDME has lower Industrial2 D7 NMAE (0.630 vs 0.638). The paper's own claim is the "best overall balance" across metrics, which these numbers support.
- **Effect sizes on ranking are small at scale.** On Industrial1, Norm-Gini is 0.933/0.944/0.952 vs ~0.924–0.927/0.937–0.938/0.950 for the endpoint models. The authors describe the "clearest ranking gains on industrial data". The calibration gains are larger in relative terms: Industrial1 D30 |PCOC−1| is 0.015, vs 0.031 for OptDist and 0.064 for ZILN.
- **One model vs per-horizon models.** The endpoint baselines are retrained per horizon. LTV-GPT produces all three horizons from one generated trajectory.

**Ablations (Industrial1, D30).**
- Without OPT (softmax tokens): NRMSE 2.290, Norm-Gini 0.895.
- Without offset: NRMSE 2.090, Norm-Gini 0.918.
- Without DARL: NRMSE 2.020, |PCOC−1| 0.034, Norm-Gini 0.938.
- Without AVG: NRMSE 1.685, Norm-Gini 0.948.
- Full model: NRMSE 1.674, |PCOC−1| 0.015, Norm-Gini 0.952.
- Dropping DARL "affects longer horizons more". AVG mainly improves ranking: "calibration and pointwise errors stay close and sometimes favor daily generation".

**Exposure bias (D30; the dataset is not stated in the text).** The generation gap G30 is the NMAE increase from oracle prefixes to generated prefixes. With teacher forcing, G30 is 0.250 and |PCOC−1| is 0.078. Scheduled Sampling (0.261) and CLEM (0.257) "slightly increase" the gap. A single monetary reward (Amount-Direct RL) gives 0.246, but its |PCOC−1| rises to 0.200. DARL gives 0.219 with |PCOC−1| 0.008, MAE 10.55 vs 11.07 and Norm-Gini 0.742 vs 0.722. The authors read this as "supporting separation of zero occurrence and positive amount."

**Other analyses.**
- **Parameter-matched (Industrial2, ~1.5M and ~3M parameters).** LTV-GPT "lowers NRMSE by 0.017–0.043 and raises Norm-Gini by 0.014–0.023 in all 12 comparisons" against the strongest baseline per metric. It has the lowest |PCOC−1| in only 2 of 6 settings.
- **Bins.** Tested from 2 to 1,024. More bins help until long-tail samples thin out, and offsets help most with small vocabularies.
- **Block length.** Larger L speeds inference and preserves calibration and ranking at moderate L, "at a potential pointwise-accuracy cost". Speedups are shown only in a figure.
- **Backbone.** Transformer, RNN, GRU and LSTM backbones give comparable accuracy, and the Transformer has the best overall balance.
- **Case study (Industrial1).** In a 30-day burst interval, OptDist underestimates peaks and GR responds late, while LTV-GPT "responds more promptly". The authors caution that this "does not summarize average daily performance across time."

**Potential.** A single model gives cumulatively consistent LTV at every horizon up to 30 days. That would remove per-horizon model maintenance for teams that need D7/D14/D30 (or arbitrary) LTV for segmentation or bidding.

**Limits and cautions stated by the authors.**
- Any-horizon means only within the configured window.
- Theory covers oracle and population cases, not finite-sample training or the deterministic deployed predictor.
- The ethics section warns against using LTV as "the sole decision criterion", since that "may systematically disadvantage users with limited purchase histories". It recommends monitoring subgroup calibration, distribution shift and feedback loops from downstream interventions.
- Industrial features are 14 anonymized behaviour channels whose semantics are confidential, and the industrial data are not released.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a careful, well-ablated adaptation of generative forecasting to LTV, with real calibration gains but small ranking gains and no online evidence

**What is new.** Each ingredient has precedent:
- CORN-style ordinal heads (CC-OR-Net already uses them for LTV).
- Hurdle / zero-inflated modelling (ZILN).
- Energy scores.
- PPO fine-tuning against exposure bias.
- Decoder-only forecasting (TimesFM).

The contribution is putting them together so that one trajectory model beats per-horizon endpoint models on calibration and roughly matches or slightly beats them on ranking. The reward design is the most useful idea to borrow. Splitting zero occurrence from positive amount, and scoring the amount with a sublinear energy score, stops the RL stage from trading calibration for pointwise error: the Amount-Direct RL baseline's |PCOC−1| jumps to 0.200, while DARL's is 0.008.

**Practical takeaways for DS teams.**
- **Evaluate LTV on all three axes.** The paper's metric set is a good template for any LTV model review: aggregate calibration (|PCOC−1|), scale-normalized pointwise error (NRMSE/NMAE) and ranking (Norm-Gini, Spearman), on all users including zeros. TimesFM on Kaggle shows why. It has the best NRMSE but is off by about 70% in aggregate.
- **Check cross-horizon consistency.** If you run separate D7/D30 models, test how often the shorter-horizon prediction exceeds the longer one. A trajectory model removes this by construction.
- **Calibration is where the gains are.** Ranking gains on the 4.3M-user cohort are around +0.002 to +0.006 Norm-Gini. That matters for bidding only if your downstream decision is sensitive to such small shifts. The calibration improvements (roughly halving |PCOC−1| vs the best baseline on Industrial1 D30) matter more for budget forecasting.
- **No online test.** There is no A/B or business-outcome result, so the operational value (ROAS, retention) is unproven.

**Adoption barriers.**
- A two-stage training pipeline (supervised, then PPO with J = 8 rollouts per user) is substantially more complex than an XGBoost or ZILN model.
- The window is capped at T = 30 days, much shorter than the "lifetime" horizons (90–365 days) many acquisition teams care about. Whether AVG and DARL hold up over longer windows is untested.
- Industrial features are opaque, which limits reproducibility.
- Significance tests use only three seeds, so the asterisks say little about robustness across data periods.

### Similar / related work

- [**Swiggy's In-House Predicted Lifetime Value Model for Customer Acquisition**](2026-09-04-swiggy-predicted-lifetime-value-multitask-mlp.md) (in this bank) — production pLTV with a multi-task MLP evaluated by Spearman and decile agreement, with the score fed into Target ROAS bidding. It is a contrast in both evaluation (ranking only) and evidence (realized business outcome vs offline only).
- [**The Window Lever: Longer Observation Windows Outweigh the Observed Effects of Data, Capacity, and Architecture in Customer Behavior Forecasting**](2026-11-20-amazon-window-lever-observation-windows-customer-forecasting.md) (in this bank) — Amazon's controlled study finding that history length matters more than architecture for customer-value forecasting. It is a useful counterweight to architecture-centric LTV papers; LTV-GPT fixes a 365-day context.
- [**TimesFM-3: A Zero-Shot Foundation Model for Multivariate Forecasting**](2026-09-03-google-timesfm3-multivariate-forecasting.md) (in this bank) — the TimesFM line LTV-GPT borrows its decoder-only backbone from. Here a fine-tuned TimesFM checkpoint (2.0-500m) is a baseline and is poorly calibrated on zero-inflated spend.
- [**A Deep Probabilistic Model for Customer Lifetime Value Prediction**](https://arxiv.org/abs/1912.07753) — Wang, Liu & Miao (2019), the ZILN loss: a point mass at zero plus a log-normal for positive LTV at one endpoint. It is the standard hurdle baseline that DARL's reward generalizes to trajectories.
- [**HT-GNN: Hyper-Temporal Graph Neural Network for Customer Lifetime Value Prediction in Baidu Ads**](https://arxiv.org/abs/2601.13013) — a multi-horizon LTV model that uses task-adaptive towers per horizon, the design LTV-GPT replaces with one trajectory.

### Jargon buster

- **PCOC (predicted-to-observed ratio)** — Sum of predictions ÷ sum of actuals. Here |PCOC − 1| measures how far total predicted LTV is from total realized LTV, i.e. aggregate calibration.
- **Normalized Gini** — The Gini coefficient of actual value when users are sorted by predicted value, divided by the Gini you would get sorting by actual value. A score of 1 means perfect ranking of who will spend most.
- **Exposure bias / teacher forcing** — Autoregressive models are trained on true past values but at inference feed on their own predictions. Early mistakes then compound, especially wrong "zero vs purchase" calls.
- **Ordinal (CORN-style) head** — Predicts the chance the value exceeds each bin boundary in turn, so predicting a bin far from the truth costs more than predicting a neighbouring one.
- **Hurdle model** — Splits a non-negative target into "is it zero?" and "if positive, how much?", each modelled separately.
- **Energy score** — A proper scoring rule for a predictive distribution given as samples. It rewards samples close to the truth and penalizes samples that collapse onto each other.
- **Temporal disaggregation** — Splitting a predicted multi-day total back into daily values so that horizons ending mid-block can be answered.
