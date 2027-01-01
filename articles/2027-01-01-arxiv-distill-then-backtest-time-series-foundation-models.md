---
id: arxiv-distill-then-backtest-time-series-foundation-models
title: "Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen"
source: "arXiv (cs.LG) — Zhiyan Wang & Xinyi Xu (independent researchers)"
url: "https://arxiv.org/abs/2612.50264"
published: "2026-12"
added: "2027-01-01"
category: forecasting-timeseries
tags: [time-series-foundation-models, backtesting, data-contamination, distillation, control-variates, forecast-evaluation, preregistration, model-selection]
novelty: 4
sourced_via: "full-text fetch"
---

# Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen

**Source:** [arXiv (cs.LG) — Zhiyan Wang & Xinyi Xu (independent researchers)](https://arxiv.org/abs/2612.50264) · Published 2026-12 · Added 2027-01-01
**Category:** Forecasting & Time Series · **Tags:** `time-series-foundation-models`, `backtesting`, `data-contamination`, `distillation`, `control-variates`, `forecast-evaluation`, `preregistration`, `model-selection`

## TL;DR

A pretrained forecaster may have seen the years you test it on, so its backtest can look too good. The months after its training cutoff are clean, but too short to judge it. This paper trains a small "student" to copy the model's forecasts, backtests the student over decades, and corrects for the remaining gap in the clean window. For eight pretrained models, this cut the squared error of the performance estimate by 74% to 97% compared with one clean year alone. A second, simpler student serves as a check on whether the model's own backtest can be trusted.

## 1. Business context

- **The old test.** Refit a model on the past, forecast the next year, repeat over decades. This works when the model has not seen the answers.
- **The new problem.** With pretrained forecasters, it is often hard to find out which years and series were in the training data.
- **The honest option is weak.** One clean year is close to a single draw, because a cold winter or a price crisis hits every series at once. In the development data, the error of a one-year estimate was 26% to 125% of the typical performance gap it tried to measure.
- **Waiting is costly.** By the time enough clean data exist, newer models may have replaced the one being tested.

## 2. Technical details

**The idea.** A year gives only 365 noisy daily scores. But it gives a very large number of exact examples of how the model behaves, because the same input returns the same forecast. Behaviour can therefore be learned far better than performance can be measured.

**The steps**

1. Collect the model's forecasts in the clean window.
2. Also collect its forecasts on past data *read backwards in time*. The levels and shocks are real, but the model is not asked for the outcomes it may have memorized.
3. Train a student to copy these forecasts. Actual outcomes are never used as targets.
4. Backtest the student over the full history.
5. Add the average score gap between model and student in the clean window, and compute an error bar.

**Two students, two jobs**

| Student | Strength | Weakness |
|---|---|---|
| Small neural network | Copies closely, so the estimate is precise | Can inherit some memorized information |
| Linear model | Can carry little memorized information | Wider intervals |

**The tests.** Eight models, including versions of TTM, Toto-2.0, Chronos-2 and TimesFM-2.5, with up to one billion parameters. They were compared with 16 standard forecasters. The main tests used stock trading ranges, wind speed and solar radiation, over 15 to 35 years, and were registered before they were run. The authors also trained models on the test years on purpose, to see whether the method would notice.

## 3. Impact — potential & realized

**Realized: squared error left, compared with the clean window alone (1.0)**

| Clean window | Network student | Linear student |
|---|---|---|
| One year | 0.03–0.26 | 0.21–0.63 |
| 90 days | 0.02–0.11 | 0.16–0.46 |

- **Error bars held.** The network student's nominal 95% intervals contained the reference value in 94.9% to 100% of cases.
- **More verdicts.** The network student settled 7% to 98% of model comparisons, and the clean window alone 1% to 80%. When the network student gave a verdict, it was right at least 99.6% of the time.
- **Less waiting.** Ninety clean days with a student were more accurate than a full clean year without one.

**Realized: when the model had seen the test years**

| Method | Result |
|---|---|
| The model's own backtest | Up to 90% of comparisons had the wrong sign |
| Network student | Its intervals often failed for the small networks, holding in only 1% to 64% of cases |
| Linear student | Met both criteria in 9 of 10 registered domain tests |

The one failure was road traffic, where the history covered one weekday per place and the clean window covered all seven. A repeat with all weekdays passed.

**Realized: six released models** on 2026 data for prices, load and river flow. All 18 backtests fell inside the range given by both students.

**Potential.** The authors suggest that whoever releases a forecaster could publish such a backtest with it. They mention language models that forecast events as an untested extension.

**Limits**

- Only single series, without extra inputs, and only absolute error were studied.
- The student sees the past only backwards. A model that depends strongly on the direction of time could be copied badly without anyone noticing.
- The clean window must resemble the history in season, weekdays and places.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — it swaps a hard measurement for an easy one

**Why it scores a 4.** The estimator itself is a control variate, the same family as CUPED. What is new is building the control variate by copying the model, so that it errs on the same days. Asking for forecasts on reversed history, to avoid triggering memory, is a clever touch.

**The failure is the best part.** One weekday in the history and seven in the window was enough to break the method. That is an ordinary data mismatch, and it gave wrong verdicts with confident error bars.

**Where I would be careful**

- *Agreement is weak evidence.* All 18 backtests of released models fell within the students' ranges, but those ranges can be wide. This does not show that the models are free of contamination.
- *It measures average skill, not your skill.* The estimate covers series like those in the history. Your products may differ.
- *Two authors, no affiliation, no replication yet.* The registered tests and the published list of failures are reassuring.

**What to do on Monday.** For any pretrained forecaster you use, write down its training cutoff and split your backtest at that date. If the lead over your baseline shrinks sharply after the cutoff, do not trust the long backtest.

### Similar / related work

- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — how small a gap a leaderboard can resolve
- [**The Hidden Look-Ahead: Point-in-Time Leakage in Electricity Market Data**](2026-10-29-arxiv-point-in-time-leakage-electricity-forecast-archives.md) (in this bank) — another way the future leaks into a backtest
- [**CovNovBench: A Benchmark for Evaluating Time Series Foundation Models under Covariate Novelty**](2026-11-26-arxiv-covnovbench-time-series-foundation-models-covariate-novelty.md) (in this bank) — testing pretrained forecasters on conditions they have not seen

### Jargon buster

- **Time series foundation model** — A forecaster pretrained on many series and used on new ones without further training.
- **Backtest** — Running a forecaster through the past and scoring it against what happened.
- **Contamination** — Test data that the model already saw in training.
- **Distillation** — Training a small model to copy the outputs of a larger one.
- **Control variate** — A related quantity that is measured more precisely and used to reduce noise. CUPED is an example.
