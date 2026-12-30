---
id: arxiv-who-idles-at-the-charger-ev-idle-time-segmentation
title: "Who idles at the charger? Concentration of idle time, transitions into idling and what transfers across electric vehicle charging settings"
source: "arXiv (eess.SY) — Nazari & Danish"
url: "https://arxiv.org/abs/2612.45619"
published: "2026-12"
added: "2026-12-30"
category: product-analytics
tags: [user-segmentation, concentration, topological-data-analysis, clustering, baselines, replication, behavioral-transitions, targeting, ev-charging]
novelty: 3
sourced_via: "full-text fetch"
---

# Who idles at the charger? Concentration of idle time, transitions into idling and what transfers across electric vehicle charging settings

**Source:** [arXiv (eess.SY) — Nazari & Danish](https://arxiv.org/abs/2612.45619) · Published 2026-12 · Added 2026-12-30
**Category:** Product Analytics & Metrics · **Tags:** `user-segmentation`, `concentration`, `topological-data-analysis`, `clustering`, `baselines`, `replication`, `behavioral-transitions`, `targeting`, `ev-charging`

## TL;DR

At workplace chargers, 45% of plugged-in time was idle: the car had stopped drawing power and still held the port. The authors segmented 656 regular users with a sophisticated mapping method and tested each claimed benefit against something simpler. Idle time was concentrated among few users, and targeting them captured about 62% of the possible relief at busy times. Simply ranking users by past idle time did as well (63%). A random group of the same size got 27%.

## 1. Business context

- **The operator's problem.** A finished car blocks a port someone else needs. Options include idle fees, reminders and valet swapping.
- **The questions.** Who idles, how do people start, and do the findings hold elsewhere?
- **The wider issue.** Segmentation projects often claim value that is never checked against a simple rule. This paper sets out to check it.

## 2. Technical details

**Data.** 60,965 cleaned sessions from Caltech and NASA's Jet Propulsion Laboratory, 2018 to 2021. Profiles use nine measures per user, such as energy, time connected, idle time and arrival hour. Two more datasets test whether results carry over: 2,921 public-charging profiles in Palo Alto and 956 from an operator in South Korea.

**Method.** A technique called Mapper draws users as a network of overlapping small groups. The authors read five user types from it. They say plainly that the statistics favour three, and that five is a choice for interpretation.

**The claim audit.** Each benefit is paired with a control that could produce the same result.

| Claimed benefit | Simpler control | Outcome |
|---|---|---|
| Finds whom to target | Rank by past idle time | Tied |
| Warns who will start idling | Distance to the long-idle group | Tied |
| Shows who sits between groups | Labels of the nearest neighbours | Tied |

Of eight claims about the method, two held up: the structure is real, and the groups can be interpreted.

## 3. Impact — potential & realized

**Realized: concentration**

- The third of users with the most idle time held 85% of it. The top 10% held 51%.
- Long-stay users were 32% of the total and accounted for 69% of idle time.

**Realized: targeting a one-hour idle limit.** Users were picked from data before July 2019 and tested on the next eight months.

| Rule (138 users) | Share of the relief from limiting everyone |
|---|---|
| Long-stay segment | 61.7% |
| Ranked by past idle time | 62.6% |
| Random users | 26.7% |

This is a simulation that assumes full compliance, and it rests on one busy site.

**Realized: how idling starts**

- Short stays that began earlier in the day were the most common starting point. 41 of 196 such transitions led to the long-stay group, against 11 of 209 for later arrivals.
- This held without any clustering. It is an association, not a cause.

**Realized: what carried over**

- In Palo Alto, the concentration and the gain from targeting replicated. The user types did not.
- South Korea does not record idle time, so the main findings could not be tested there.

**Limits stated by the authors**

- User IDs exist for 73% of sessions, so the types describe regular, identifiable users.
- Drivers might respond to a real limit in ways the simulation ignores. Field trials are needed.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — the best result is the one where the method ties

**Why it scores a 3.** The behavioural findings are specific to charging. The audit table is general, and few segmentation papers would print one that undercuts their own method.

**What segments are for.** Here the segment tells you *who* these people are: all-day parkers whose cars charge slowly. The ranking tells you *which* people to contact. Those are different jobs, and only the second needs a model that beats a sort.

**Where I would be careful**

- *The 32% and 69% figures are partly built in,* because idle time helped define the group. The authors say so and give the ranking-based figures too.
- *Past idle time works because habits persist.* It will miss new idlers.

**What to do on Monday.** Take your current segmentation and one decision it supports. Compare it with sorting customers by last quarter's value of the metric you care about. If it ties, keep the segments for explaining and use the sort for targeting.

### Similar / related work

- [**Probabilistic Forecasting of Electric Vehicle Charging in a Time-varying Hierarchical Infrastructure**](2026-10-15-arxiv-conformal-hierarchical-ev-charging-forecast.md) (in this bank) — forecasting demand at chargers
- [**Does recent match performance improve Bayesian football forecasts beyond Elo ratings? Evidence from five European leagues**](2026-12-11-arxiv-bayesian-football-forecasts-recent-form-elo.md) (in this bank) — another test of what an addition brings over a simple rating

### Jargon buster

- **Idle time** — Time a car stays plugged in after it stops drawing power.
- **Gini coefficient** — A 0-to-1 measure of how concentrated something is. It was 0.69 for idle time here.
- **Topological data analysis** — Methods that describe the shape of data, here as a network of overlapping groups.
- **Out-of-sample test** — Checking a rule on data from after the period used to build it.
