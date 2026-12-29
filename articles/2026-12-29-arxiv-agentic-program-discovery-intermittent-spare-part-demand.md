---
id: arxiv-agentic-program-discovery-intermittent-spare-part-demand
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
source: "arXiv (cs.LG) — Sifa, Bell, Deußer & Berghaus (Lamarr Institute, Fraunhofer IAIS, University of Bonn)"
url: "https://arxiv.org/abs/2612.43594"
published: "2026-12"
added: "2026-12-29"
category: forecasting-timeseries
tags: [intermittent-demand, forecast-evaluation, scaled-errors, metric-aggregation, llm-agents, program-search, exponential-smoothing, inventory]
novelty: 3
sourced_via: "full-text fetch"
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

**Source:** [arXiv (cs.LG) — Sifa, Bell, Deußer & Berghaus (Lamarr Institute, Fraunhofer IAIS, University of Bonn)](https://arxiv.org/abs/2612.43594) · Published 2026-12 · Added 2026-12-29
**Category:** Forecasting & Time Series · **Tags:** `intermittent-demand`, `forecast-evaluation`, `scaled-errors`, `metric-aggregation`, `llm-agents`, `program-search`, `exponential-smoothing`, `inventory`

## TL;DR

Most spare parts are not ordered in most months, which makes them hard to forecast. The authors let a language model on their own hardware write short forecasting programs, without showing it the demand data. The programs came close to a statistical model that needs almost nine hours to fit. The finding with wider reach is about scoring. Under the averaging used in recent work, simply predicting each part's past median beat every fitted method they ran.

## 1. Business context

- **The decision.** Good spare-part forecasts prevent shortages without filling warehouses.
- **The constraint.** Demand data is commercially sensitive, and contracts often limit where it can be processed. That favours tools that run locally.
- **The usual options.** Simple smoothing rules are cheap but fixed in form. Fitted models are more flexible but must be refitted for every item, or retrained on the whole catalogue.

## 2. Technical details

**The search**

- A language model proposes a short Python function. A test harness runs it on past data and returns only a score.
- Each session has 30 rounds. Four openly available models were tried, 1,080 proposals in all.
- The finished program runs alone. The language model is not needed to forecast.

**Data.** 10,503 monthly series from three public collections: Royal Air Force spare parts (89% of months are zero), car parts (74%) and automotive parts (21%). The test period was locked away until one final scoring run.

**Compared with.** Croston-type smoothing, a state-space model (iETS), a Gaussian process built for many zeros (TweedieGP) and a neural network (TiDE).

**Why the usual score misleads.** Recent work computes a root error for each item, then averages. Two things follow:

- On two of the collections, 19% and 30% of items had no demand at all in the development window. Predicting zero scores perfectly on them.
- The square root shrinks large misses on items that do sell, so the empty items count for too much.

The authors keep the same item-level error but combine it differently: average the squared errors first and take the root once, or score total demand over the period.

## 3. Impact — potential & realized

**Realized (lower is better)**

| Method | Average of item scores | Pooled error | Total over the period |
|---|---|---|---|
| Past median | **0.648** | 1.294 | 1.622 |
| Past mean | 0.697 | 1.274 | 1.513 |
| TweedieGP | 0.679 | **1.259** | **1.445** |
| Best model's programs (a different model per column) | 0.662 | 1.260 | 1.472 |

- **The first column rewards the wrong thing.** On the Air Force data the median is zero for every item, so the "winner" would stock nothing.
- **There is little room to improve.** Even a forecaster that knew the future, limited to one number per item, would beat the past mean by only 11% on the pooled error. All the fitted methods sit close together.
- **Programs match, they do not win.** On the pooled error one model's programs were statistically indistinguishable from TweedieGP. The other three were slightly worse, and all four were worse on period totals.
- **Cost.** Forecasting the whole catalogue took 0.35 seconds, against about nine hours of fitting for TweedieGP.

**What the programs contain.** Weighted averages that favour recent months, in 7 to 38 lines. The authors say they contain no new forecasting idea.

**Limits stated by the authors**

- There are three collections and one test period.
- Demand fell in the test period, which favours methods that forecast slightly low.
- The language models may have seen these public datasets during training.
- Inventory outcomes were not measured, so a better score may not mean better ordering.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — come for the agent, stay for the broken metric

**Why it scores a 3.** The agent rediscovers smoothing with sensible constants, as the authors openly say. The scoring result matters more, and it is easy to check on your own data.

**The question behind the metric.** Which number should the forecast be? If you order stock to meet expected demand, you want the mean. An error that is lowest at the median will steer you to zero on slow-moving items. The choice of average quietly changes the goal.

**Where I would be careful**

- *"No data leaves the building" is about where the model runs.* The model also never sees the series, only scores. That is good practice, though scores still carry some information.
- *A few big items dominate the pooled error.* Fixing one weighting problem creates another. Reporting both, plus a cost-based measure, is safer than picking one.

**What to do on Monday.** Add two rows to your forecast comparison: "always zero" and "past median". If either beats your model, look at how you average the errors before you look at the model.

### Similar / related work

- [**The Forecast Says Zero. The Warehouse Says Otherwise.**](2026-09-25-nixtla-intermittent-demand-zero-forecast-trap.md) (in this bank) — the same trap explained for practitioners
- [**Average first, then normalise: Pitfalls of relative scores in forecast evaluation**](2026-12-07-arxiv-average-first-then-normalise-relative-scores-forecast-evaluation.md) (in this bank) — why the order of averaging changes the winner
- [**Autoscience: How We Built Agent-Driven ML Exploration at Faire**](2026-09-17-faire-autoscience-agent-driven-ml-exploration.md) (in this bank) — agents proposing and testing models in a company setting

### Jargon buster

- **Intermittent demand** — Sales that are zero in most periods, with occasional orders.
- **Croston's method** — A classic rule that forecasts the size of orders and the time between them separately.
- **Scaled error** — A forecast error divided by how much the series normally moves, so items of different size can be compared.
- **Oracle** — An imaginary method that knows the answer, used to show the best score possible.
- **Gaussian process** — A flexible statistical model that also gives uncertainty, often slow to fit.
