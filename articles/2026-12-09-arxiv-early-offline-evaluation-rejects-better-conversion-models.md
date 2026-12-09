---
id: arxiv-early-offline-evaluation-rejects-better-conversion-models
title: "When Early Offline Evaluation Rejects Better Conversion Models"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.13650"
published: "2026-12"
added: "2026-12-09"
category: personalization-recsys
tags: [conversion-rate-prediction, delayed-feedback, offline-evaluation, model-selection, ipcw, label-imputation, group-sequential-testing, bias-margin, censoring, criteo]
novelty: 4
sourced_via: "full-text fetch"
---

# When Early Offline Evaluation Rejects Better Conversion Models

**Source:** [arXiv (cs.LG)](https://arxiv.org/abs/2612.13650) · Published 2026-12 · Added 2026-12-09
**Category:** Personalization & Recommender Systems · **Tags:** `conversion-rate-prediction`, `delayed-feedback`, `offline-evaluation`, `model-selection`, `ipcw`, `label-imputation`, `group-sequential-testing`, `bias-margin`, `censoring`, `criteo`

## TL;DR

Teams often screen conversion-rate (CVR) models offline on recent clicks, counting every not-yet-converted click as a negative. The paper proves this favours the model with the lower average logit on the conversions still pending. On Criteo data with 30-day labels, a delayed-feedback network had the lower mature log loss in all 8 windows, yet a comparison one day after each window rejected it every time. The proposed fix is a sequential rule that declares a winner only when two corrections (IPCW and label imputation) agree, with a bias margin on imputation. On Criteo with 7-day labels it chose wrongly in 2.5% of comparisons, against 25.0% for direct comparison. In a 21-week e-commerce replay it never chose wrongly.

## 1. Business context

- **The screen.** Ads and recsys platforms retrain CVR models often. Before an online test, the candidate and the production model score the same recent clicks and the lower log loss goes forward, with unconverted clicks counted as negatives.
- **The catch.** Conversions are usually credited within 30 days, so labels are complete only a month later. On the Criteo data only 34% of eventual conversions are visible one day after the click. Teams either wait up to a month or screen on labels that are still arriving.
- **Why it bites.** The error has a predictable direction. A model trained only on visible labels learns too low a conversion rate and predicts lower on the pending conversions, which the early screen scores as negatives. In the paper's words, such a screen "would discard the very training method designed to cope with delayed labels."
- **Gap addressed.** Delayed-feedback corrections (IPCW, label correction) were built to make *training* losses unbiased, and those papers evaluate on test sets with complete labels. This paper studies the evaluation step itself: picking between two fixed models before labels are complete, and deciding when that comparison can be trusted.

## 2. Technical details

- **Decision task.** The truth is the mature mean log-loss difference Δ on the window's own clicks. A rule may decide only at pre-specified looks k ∈ {1,2,3,5,7,10,14,21} days after the window (only k < H for shorter horizons). Each comparison ends as an early right decision, an early wrong decision, or a wait until maturity. The paper reports outcome shares, mean waiting days (a wait counts as H) and regret (mean |Δ| × wrong). A difference is "clear" if its mature |z| ≥ 3.
- **Proposition 1 (direction of bias).** Log loss is linear in the label, so each click's difference splits as yᵢαᵢ + βᵢ, with αᵢ the logit difference (B − A). The direct estimate's bias equals minus the sum of αᵢ over still-pending conversions, divided by n. Every wrong direct decision therefore favours the model with the lower average logit on pending conversions.
- **Real-time warning sign.** Pending logits can't be seen, but each model's mean prediction can. Of 7,685 early direct-comparison wins for the model with the *higher* mean prediction, only 1 was wrong (0 of 4,630 among realistic pairs). Wins for the lower-mean model were wrong in 0.3–96.5% of cases, depending on the setting.
- **Correction 1, IPCW.** Pseudo-label ŷ = y(τ)/F(e), where F is the history's delay CDF. There is also a grouped variant (per campaign or category, shrunk to the global F). It assumes delays don't depend on features and don't speed up or slow down.
- **Correction 2, imputation** (Wang et al.'s label-corrected loss, used here for evaluation). Unconverted clicks get μ(x,e) = P(y=1 | x, D>e), fitted by monotone GBDT on history clicks replicated at sampled elapsed times. It fails when the conversion rate changes, when delays change, or when a candidate was trained with the same μ. With a shared μ, the first-look estimate was biased toward the soft-label candidate in 36/36 and 36/36 splits (median biases of 21% and 64% of the mature difference). The paper therefore fits training and evaluation imputation models on disjoint halves of the history users.
- **Sequential boundaries.** Lan–DeMets error spending with O'Brien–Fleming-type spending, two-sided α = 0.05, user-clustered SEs. The information fraction comes from the history delay distribution (0.45 to 0.92 on Criteo). In simulated exact ties with exact correction models, false crossings were 4.6% for both corrections (nominal 5%).
- **Why a significance test isn't enough.** If μ is correctly specified but estimated from a finite history, imputation crossed the boundary in **97.8%** of exact ties at full traffic. IPCW with an estimated F crossed in 7.2%. The correction's bias does not shrink with traffic, but the SE does.
- **Bias margin (Impute+floor).** Assume μ errs by at most εμ on each unconverted click. The bias is then ≤ ε·b_k, with b_k = n⁻¹Σ|αᵢ|(1−yᵢ(τ))μᵢ. A winner needs |Δ̂_k| − ε·b_k ≥ c_k·s_k. ε = 0.05 was set from the development windows (90th percentile of realized bias / b_k was 5.7%). False crossings at ties fell to 2.7%, and to 1.0% for the combined rule.
- **Recommended rule: IPCW ∧ Impute+floor.** Both corrections must cross their boundaries with the same sign at the same look. This is the logic of an intersection–union test, so the rule inherits the error bound of either component whose boundaries are valid. Within campaigns or categories it uses ε = 0.10 plus grouped IPCW. An adaptive variant widens ε to max(0.05, |O_k−E_k|/R_k) using the **arrival ratio O_k/E_k** (observed vs history-expected arrivals), which the paper recommends reporting with every early decision.
- **Data.** D1 is the Criteo Attribution Modeling for Bidding dataset: 5,947,563 clicks over 31 days, 13.6% CVR, median delay 3.7 days, 34/63/90% converted within 1/7/21 days. D2 is REES46 e-commerce (unit = first daily product view): 16,282,697 units, 3.4% CVR, median delay about 5 minutes, 78/90/98% within 1/7/21 days. D2x covers 10% of users over 7 months (24,368,781 units).
- **Models and pairs.** 17 pairs, 8 of them realistic: LR vs GBM, stale vs fresh GBM, visible vs soft labels, feature removals, DNN vs DNN+Chapelle delayed-feedback model, GBM vs DNN, and soft-label GBM vs delayed-feedback DNN. Six P5 pairs are calibration stress tests (a logit shifted by ±0.05/0.1/0.2). Models are LightGBM and a two-layer PyTorch MLP.
- **Timing designs.** *Strict timing* fits corrections on [w−H−7, w−H) with candidates trained on labels visible at the window start: Criteo with H=7 (5 windows), REES46 with H=14 (8 windows), and a preregistered 21-week replay with H=30 (Nov 2019–Mar 2020). A *complete-history* analysis (6 development + 2 holdout windows) was used for all modelling choices.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Criteo, 7-day labels (40 comparisons).** Direct comparison was wrong in 10 (25.0%), including 8 of the 19 with a clear difference. Waiting a fixed 3 days on visible labels was wrong in 30.0%. The recommended rule was wrong once (2.5%), on a near tie with |Δ| < 0.2 SE. It decided after 4.0 days on average vs 2.9 for direct comparison, and waited until maturity in 40% of comparisons.
- **REES46, 14-day labels (64 comparisons).** Direct comparison was right in all 64 (1.2 days on average). The rule decided 61 correctly and early, waited on 3, and averaged 1.8 days.
- **30-day replay (168 comparisons).** Direct comparison was wrong 16 times (9.5%), across 13 of 21 windows. Comparing on the month-old mature audit batch was wrong 29 times (17.3%), with the highest regret (0.062×10⁻³). The rule was wrong 0 times (151 early right, 17 waited) and averaged 4.5 days vs 3.5 for direct comparison. That was 1.4 days sooner than an equally error-free test on imputed labels at day 3 (5.9 days). Imputation with a margin alone was also never wrong there, and 0.5 days faster.
- **Complete history.** The rule made no wrong decision at full traffic on any development or holdout window, for all 17 pairs. Each correction alone failed somewhere: IPCW where delays depend on features, imputation on a holdout where the purchase rate was 7.0% below the history. A feature-conditional delay model made IPCW *worse* (14.7% → 26.5% wrong on holdout).
- **Known blind spot.** When the conversion rate and the delays shift in opposite directions, early arrivals look normal (arrival ratio 1.03/0.97). The rule was then wrong in 170/360 and 190/360 of P5 comparisons, mostly on clear differences. Its one real error happened under such a shift: CVR 4.4% above the history, with arrival ratio 1.006 on day 1.
- **Limits.** The evidence comes from two public datasets, with Criteo subsampled and only 31 days long. The candidate model families are limited. 21 windows are too few for the preregistered bound: 59 would be needed, so the registered criterion "could select no rule". Code and a stand-alone tool "will be released".

**Potential.** The paper gives a drop-in screening protocol for any team that gates CVR or other delayed-label models offline: the mean-prediction warning sign, disjoint imputation models, agreement plus a margin at fixed looks, and the arrival-ratio diagnostic. The authors expect the "more traffic makes a biased correction more confident" effect wherever missing labels are filled by a model fitted elsewhere, including IR test collections with model-predicted relevance.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A sharp diagnosis plus a usable rule for a screen almost every ads team runs

IPCW, label imputation, group-sequential boundaries and partial identification are all existing tools. What's new is turning them on paired *model selection*. Proposition 1 is the kind of one-line result that changes practice: early screens systematically reward under-predicting models, which means the delayed-feedback models teams build get rejected. The "finite-history bias plus huge traffic equals confident wrong answers" point (97.8% false crossings at exact ties) generalises well beyond CVR, to any evaluation that plugs in model-imputed labels. The evaluation design is unusually honest: strict timing, a preregistered replay, a mapped failure boundary, and an admission that the registered criterion couldn't pick a rule. It falls short of a 5 because the evidence comes from two public datasets and simple model families. The cheap wins (the mean-prediction check and the arrival ratio) are what most teams will copy first.

### Similar / related work

- [**Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps**](2026-12-01-arxiv-drift-or-immaturity-cohort-maturity-correction.md) (in this bank) — the same provisional-label trap in cohort monitoring, where unmatured outcomes counted as negatives mislead drift detectors and get worse with more data.
- [**How Much Fresh Data Should CTR Recalibration Use? A Temporal Evaluation of Post-hoc Calibration**](2026-11-03-arxiv-ctr-recalibration-temporal-evaluation-fresh-data.md) (in this bank) — temporal evaluation of calibration updates in ads, the kind of logit-level change the P5 stress-test pairs mimic.
- **Komiyama & Matsuda, worst-case comparison of survival models** — partial-identification bounds on Brier-score differences under censoring. This paper's bias margin narrows that worst-case interval, and its worst-case baseline never decided early.

### Jargon buster

- **Delayed feedback** — Conversions arrive days after the click, so a click with no conversion yet may be a true negative or a pending positive.
- **IPCW (inverse probability of censoring weighting)** — Up-weights each conversion already seen by 1 / P(it would have arrived by now), so arrived conversions stand in for pending ones.
- **Label imputation** — Replaces an unconverted click's 0 with a model's probability that it will still convert.
- **Group-sequential boundaries** — Thresholds for a test checked at a few planned looks, made wider early on so repeated peeking keeps the overall false-positive rate at α.
- **Intersection–union test** — Declare a result only if every component test agrees, so the combined test is at least as safe as any valid component.
