---
id: arxiv-bike-sharing-demand-bursts-rebalancing
title: "Modeling Demand Bursts for the Optimization of Bike Sharing System Rebalancing"
source: "arXiv (stat.AP) — Peri, Chiariotti & Zanella (University of Padova)"
url: "https://arxiv.org/abs/2612.28605"
published: "2026-12"
added: "2026-12-31"
category: forecasting-timeseries
tags: [demand-modeling, poisson-process, batch-arrivals, queueing, inventory, goodness-of-fit, bike-sharing, trace-replay]
novelty: 3
sourced_via: "full-text fetch"
---

# Modeling Demand Bursts for the Optimization of Bike Sharing System Rebalancing

**Source:** [arXiv (stat.AP) — Peri, Chiariotti & Zanella (University of Padova)](https://arxiv.org/abs/2612.28605) · Published 2026-12 · Added 2026-12-31
**Category:** Forecasting & Time Series · **Tags:** `demand-modeling`, `poisson-process`, `batch-arrivals`, `queueing`, `inventory`, `goodness-of-fit`, `bike-sharing`, `trace-replay`

## TL;DR

Planning tools for bike sharing usually assume riders arrive one by one at random. At some busy New York stations they arrive in bursts. Only about 2% to 7% of stations showed this pattern, depending on the hour and direction, but they carried a larger share of trips. At one station, the usual model said 15 bikes were enough to keep failed trips under 5%. Replaying real trips showed 22 were needed, and a model with bursts said 20.

## 1. Business context

- **The cost.** Moving bikes between stations is the largest operating cost for modern systems, according to the authors.
- **The decision.** For each station, how many bikes should be there at the start of rush hour? Too few and riders find it empty. Too many and they cannot return a bike.
- **The assumption.** Most tools treat pick-ups and returns as independent random events at a steady rate, known as a Poisson process. Two stations with the same average then need the same stock, even if one gets its riders in groups.

## 2. Technical details

**The data.** Public CitiBike trips for weekdays in May 2022, 2023 and 2024. Three one-hour windows: 8–9 AM, 12–1 PM and 5–6 PM. Rainy hours were removed.

**Three models of a station**

| Model | Idea |
|---|---|
| Standard queue (Poisson) | One rider at a time, at random |
| Batch arrivals | Groups arrive at random, and group size varies |
| Pareto gaps | Mostly short gaps with occasional very long ones |

**Sorting the stations.** The authors test whether gaps between trips fit the standard model (a Kolmogorov–Smirnov test, fitted and tested on different thirds of the data). They then test again after setting aside gaps under 60 seconds. If the standard model fails the first test and passes the second, the station is treated as bursty.

**From model to decision.** For two stations, they compute the share of riders turned away for each starting number of bikes. The benchmark is a replay of the recorded trips.

## 3. Impact — potential & realized

**Realized: few stations, more trips.** Between 87% and 92% of stations fitted the standard model in both directions. Among stations with bursty pick-ups:

| Window | Share of stations | Share of all trips |
|---|---|---|
| 8–9 AM | 2.4% | 5.3% |
| 12–1 PM | 4.4% | 8.3% |
| 5–6 PM | 5.9% | 12.3% |

At these stations, 45% to 63% of pick-ups happened in groups of two or more. They cluster in Midtown, Lower Manhattan, around Central Park and in Downtown Brooklyn.

**Realized: bikes needed at 8 AM to keep failures under 5%**

| Station | Replay of real trips | Standard model | Batch model | Pareto model |
|---|---|---|---|---|
| Murray Hill (83 docks) | 22 | 15 | 20 | not tested |
| Upper West Side (39 docks) | 12 | 9 | 12 | 13 |

**Realized: the burst models are not always better**

- In the evening at Murray Hill, with 60 docks, the replay gave 0.42% failures. Bursts in pick-ups alone gave 0.47%. Bursts in both directions gave 1.89%.
- At the Upper West Side station with only five bikes at the start, the standard model was the closest of the three.

**Potential.** Safety margins could be set for the stations that need them instead of across the whole system. The savings themselves were not measured.

**Limits**

- Trip records show only successful trips. Riders who found no bike are missing, so demand is understated.
- Bursty stations are not a fixed set. The share varied by season and between weekdays and weekends.
- The authors could not separate the causes, such as trains arriving, tourism or groups riding together. Being close to a subway stop did not explain the pattern.
- The impact on stock was tested at two stations.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a small change to a standard model that alters the decision

**Why it scores a 3.** Batch arrivals are textbook queueing theory. The contribution is testing the assumption station by station and carrying it through to "how many bikes".

**The general lesson.** Two series can have the same average and need different stock. If your forecast feeds a capacity or inventory decision, the variance around the mean matters as much as the mean. Checkout lanes, call centres and API limits all have this shape.

**Where I would be careful**

- *Passing the test is not proof of a good fit.* Quiet stations have few trips, so the test can hardly reject anything there. Part of the 87–92% may reflect low power.
- *Averaging p-values over three folds* is a convenient rule, not a formal test.
- *The benchmark is not independent.* The model settings appear to come from the same trips that are replayed. A later month would be a fairer check.
- *The two stations were chosen as examples* of unusual patterns. They do not tell you the average gain.

**What to do on Monday.** For your main demand series, divide the variance of the counts by their mean, per hour and location. For a Poisson process the ratio is about 1. List the locations above 2, and check whether your safety stock treats them like all the others.

### Similar / related work

- [**Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting**](2026-12-29-arxiv-agentic-program-discovery-intermittent-spare-part-demand.md) (in this bank) — another demand pattern that breaks standard models
- [**Which gates matter? An empirical study of post-detection alert filtering for low-count business metrics**](2026-12-25-arxiv-which-gates-matter-alert-filtering-low-count-metrics.md) (in this bank) — decisions on noisy low counts
- [**Who idles at the charger? Concentration of idle time, transitions into idling and what transfers across electric vehicle charging settings**](2026-12-30-arxiv-who-idles-at-the-charger-ev-idle-time-segmentation.md) (in this bank) — managing occupied spots at charging stations

### Jargon buster

- **Poisson process** — Events that happen independently at a steady average rate. The number per hour then has a variance equal to its mean.
- **Batch arrivals** — Events that come in groups instead of singly.
- **Rebalancing** — Moving bikes by truck so stations are neither empty nor full.
- **Kolmogorov–Smirnov test** — A test of whether data could have come from a given distribution, based on the largest gap between the two curves.
- **Trace replay** — Running recorded events through a simulated system to see what would have happened.
