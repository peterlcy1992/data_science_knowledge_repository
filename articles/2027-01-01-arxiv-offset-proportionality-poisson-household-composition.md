---
id: arxiv-offset-proportionality-poisson-household-composition
title: "Testing the Proportionality Assumption of an Offset When Exposure Is a Number of Persons: Poisson Regression Controlling for Age and Sex Composition"
source: "arXiv (stat.ME) — Song & Hong (Korea University)"
url: "https://arxiv.org/abs/2612.49718"
published: "2026-12"
added: "2027-01-01"
category: statistical-modeling
tags: [poisson-regression, offset, count-data, exposure, rates, composition-effects, type-i-error, health-data]
novelty: 3
sourced_via: "full-text fetch"
---

# Testing the Proportionality Assumption of an Offset When Exposure Is a Number of Persons: Poisson Regression Controlling for Age and Sex Composition

**Source:** [arXiv (stat.ME) — Song & Hong (Korea University)](https://arxiv.org/abs/2612.49718) · Published 2026-12 · Added 2027-01-01
**Category:** Statistical Modeling · **Tags:** `poisson-regression`, `offset`, `count-data`, `exposure`, `rates`, `composition-effects`, `type-i-error`, `health-data`

## TL;DR

Count models often use an offset, such as the log of household size, to turn counts into rates per person. This assumes that twice as many people means twice the count. The usual check of that assumption can fail for the wrong reason, because larger households also have a different mix of ages. In simulations where the assumption was true, the plain check rejected it in 19% to 100% of samples. A model that accounts for age and sex brought this down to about 5%, using only household totals.

## 1. Business context

- **The habit.** Visits per member, tickets per seat, crimes per resident: analysts put the log of the headcount into the model with its coefficient fixed at 1.
- **The assumption.** With everything else equal, doubling the headcount doubles the expected count.
- **The trap.** In the Korean data used here, people living alone made 25.5 medical visits a year. People in four-person households made 11.5. But 66% of those living alone were 65 or older, against 2.5% in four-person households. Much of the gap is age, not household size.
- **Why it matters.** A wrong offset also shifts the other coefficients, such as the effect of income.

## 2. Technical details

**The quantity of interest.** The coefficient of log headcount, called b1. If b1 is 1, the offset is right. If it is below 1, each person generates fewer events in larger groups.

**Four ways to estimate b1**

| Model | Data needed | How it handles age and sex |
|---|---|---|
| Plain | Totals | Ignores them |
| Shares as covariates | Totals and member ages | Adds the share of each age–sex group as a predictor |
| Person-level | One row per person | Own group, plus the household's shares |
| Household-total (proposed) | Totals and member ages | Sums an expected count for each member, then scales by headcount |

**Why adding shares is not enough.** A household total is a sum over its members, so its logarithm is not a straight-line function of the shares. This pushes b1 too high.

**Fitting it.** The proposed model is an established type (a composite link function). It can be fitted by repeating an ordinary Poisson regression, five times in this study. Standard errors were robust to extra variance and to repeated observations of the same household.

**The evidence.** 31 simulated settings with 5,000 samples each, built from real household compositions. Then the Korea Health Panel for 2019–2024: 32,427 household-years and 71,207 person-years.

## 3. Impact — potential & realized

**Realized: false rejections when the assumption was true** (should be 5%)

| Model | Medical visits | Dental visits |
|---|---|---|
| Plain | 94–100% | 19–69% |
| Shares as covariates | 7.5–10.2% | 5.5–6.4% |
| Person-level | 5.0–6.3% | 5.2–6.0% |
| Household-total | 4.8–5.9% | 5.0–6.1% |

**Realized: b1 in the real data**

| Model | Medical visits | Dental visits |
|---|---|---|
| Plain | 0.421 | 0.801 |
| Person-level | 0.784 | 0.921 |
| Household-total | 0.783 | 0.920 |

- **Totals were enough.** The proposed model gave almost the same answer as individual records.
- **The offset was still not right.** With age and sex controlled, visits per person were 14% lower (medical) and 5% lower (dental) when household size doubled. After adding health status and insurance type, the medical figure was 7%.
- **The offset moved the income effect.** The coefficient of total household income went from −0.058 to −0.098 for medical visits, and from 0.220 to 0.148 for dental visits. With income per person, it hardly changed.

**Potential.** The method suits data that only exist as totals, such as crimes by district. The authors say that further research is needed before using it there.

**Limits**

- If people's use depends on whom they live with, false rejections can rise. They reached 9.6% in one form at the size seen in the data, and 19.9% when that size was doubled.
- Differences other than age and sex remain in b1.
- Visits were reported by one person for the whole household, and missing counts were set to zero.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a small check for a very common modelling habit

**Why it scores a 3.** The model type dates from 1981. The value is in showing how badly the standard check fails, and how little data the repair needs.

**Where this shows up in product work.** "Per seat", "per employee" and "per store visitor" all divide by a headcount. Large accounts do not just have more seats. They have a different mix of admins, power users and dormant logins. Tickets per seat can fall with account size for that reason alone.

**Where I would be careful**

- *It needs the mix.* You must know the composition of each unit, even if you only have total counts.
- *b1 below 1 is not a cause.* It says that use per person is lower in larger units, not that growing the unit would lower it.
- *Passing the test is not proof.* The authors make this point too. A wide interval around 1 tells you little.

**What to do on Monday.** Find one model that uses an offset. Refit it with the log headcount as a normal predictor, plus the mix of user types. If the coefficient is clearly not 1, check whether your other conclusions survive.

### Similar / related work

- [**Airport-level runway-incursion rates normalized by movements**](2026-11-27-arxiv-runway-incursion-hierarchical-shrinkage-ranking-uncertainty.md) (in this bank) — rates per unit of exposure, and what the ranking hides
- [**How much is lost by conditioning on the number of events?**](2026-12-29-arxiv-how-much-lost-conditioning-number-of-events.md) (in this bank) — another modelling choice in count data
- [**Modeling Demand Bursts for the Optimization of Bike Sharing System Rebalancing**](2026-12-31-arxiv-bike-sharing-demand-bursts-rebalancing.md) (in this bank) — testing a standard Poisson assumption before relying on it

### Jargon buster

- **Offset** — A predictor whose coefficient is fixed at 1. It turns a model of counts into a model of rates.
- **Exposure** — The amount of opportunity for an event, such as people, hours or miles.
- **Composition effect** — A difference between groups caused by who is in them, not by how similar people behave.
- **Type I error rate** — How often a test rejects something that is true.
- **Overdispersion** — Counts that vary more than a Poisson model expects.
