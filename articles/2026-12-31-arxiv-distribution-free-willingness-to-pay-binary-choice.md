---
id: arxiv-distribution-free-willingness-to-pay-binary-choice
title: "Distribution-Free Inference on Willingness-to-Pay in Binary Choice Experiments"
source: "arXiv (econ.EM) — Pitman & Torgovitsky (University of Chicago)"
url: "https://arxiv.org/abs/2612.47305"
published: "2026-12"
added: "2026-12-31"
category: statistical-modeling
tags: [willingness-to-pay, choice-experiments, partial-identification, logit, pricing-research, bounds, confidence-intervals, isotonic-regression]
novelty: 4
sourced_via: "full-text fetch"
---

# Distribution-Free Inference on Willingness-to-Pay in Binary Choice Experiments

**Source:** [arXiv (econ.EM) — Pitman & Torgovitsky (University of Chicago)](https://arxiv.org/abs/2612.47305) · Published 2026-12 · Added 2026-12-31
**Category:** Statistical Modeling · **Tags:** `willingness-to-pay`, `choice-experiments`, `partial-identification`, `logit`, `pricing-research`, `bounds`, `confidence-intervals`, `isotonic-regression`

## TL;DR

To learn what people would pay for something, researchers offer random prices, record yes or no, and fit a logit curve. The curve then fills in everything between and beyond the tested prices. This paper shows how much you can say without the curve: a range, with valid confidence intervals. Re-analysing a well-known study of job benefits, most conclusions held. The estimate for overtime, tested at only two prices, went from a single value of $0.88 an hour to anything between −$1.52 and $4.59.

## 1. Business context

- **The use.** Yes/no price experiments are standard in environmental, health and labour economics. The same design fits any "would you take this at price X?" test.
- **The problem.** An average willingness to pay depends on people whose limit lies above the highest price or below the lowest. The experiment never observes how far beyond. A fitted curve makes up that part.
- **The risk.** Two teams with the same data and different curves can report different averages, and nothing in the data settles it.

## 2. Technical details

**What the data do tell you.** At each tested price you learn the share of people who say no. Between two prices you know how many people have their limit there, but not where.

**The bounds.** Push everyone to the lower end of each gap and you get the smallest possible average. Push everyone to the upper end and you get the largest. The authors show that every distribution between these extremes fits the data equally well. They derive similar ranges for the median, other quantiles and the spread.

**Choke prices.** To get a finite range for the average, you must state a price at which nobody would accept and one at which everybody would. Without them, the paper says, the experiment contains no information about the average.

**Two versions**

- Keep a logit for the shares at tested prices, but drop its extrapolation.
- Use the raw shares only. These can come out in an impossible order by chance, so the authors build confidence intervals that stay valid when that happens.

**The re-analysis.** Data from Mas and Pallais (2017), an experiment with 4,724 call-centre applicants. Each chose between a standard 40-hour job and an alternative at a random wage difference. The authors keep the original study's correction for applicants who did not read the offer.

## 3. Impact — potential & realized

**Realized: average willingness to pay per hour (upper choke price $10)**

| Job feature | Logit estimate | Range without the curve |
|---|---|---|
| Flexible schedule | $0.48 | $0.65 to $1.82 |
| Flexible number of hours | −$0.22 | $0.13 to $0.82 |
| Work from home | $1.33 | $1.53 to $3.00 |
| Avoiding a 50-hour job (two prices tested) | $0.88 | −$1.52 to $4.59 |

- **In three of four flexibility tests, the logit estimate fell below the whole range.** The curve could not fit both the jump near zero and the people who would give up more than $5.
- **The headline result held.** On average, applicants would pay at least $3.06 an hour, 19% of wages, to avoid a job where the employer controls the schedule. This holds for any upper choke price.
- **Most workers place little value on a flexible schedule.** The median is between $0 and $0.25, which supports the original study.

**Realized: gender differences weakened**

- The logit put the gap between women and men at $2.16 for avoiding employer discretion. Without the curve, the range is $0.61 to $4.91, and its confidence interval runs from −$0.95 to $6.56.
- For working from home, the range is $0.53 to $3.27, with a confidence interval from −$3.16 to $7.79.
- The authors say these differences may be artifacts of the logit.

**The authors' message.** The curve matters most when few prices are tested, or when the prices do not cover what people would really pay.

**Limits**

- The width of the range depends on the choke prices you choose. For employer discretion, the upper end moves from $3.56 to $6.25 as the upper choke price goes from $6 to $12.
- Uncertainty in the share of inattentive applicants is not included in the intervals.
- The confidence intervals for quantiles are conservative, meaning wider than necessary.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns "the logit says $0.88" into an honest answer

**What is new.** The basic bounds have been known since the 1990s. The paper adds sharp ranges for the spread and the quantiles, and confidence intervals that work with messy real shares.

**The best argument here is the overtime row.** Two prices and a curve gave a number with a dollar sign and two decimals. The data were consistent with people wanting overtime and with people paying to avoid it.

**Design beats analysis.** The cure for a wide range is more prices, spread further out. That decision is made before any data arrive.

**Where I would be careful**

- *Bounds can be too polite.* If you truly believe willingness to pay is smooth, a range that allows everyone to sit at one end of each gap is very cautious.
- *An average may be the wrong target.* For setting a price you need the share who say yes at the prices you are considering. The experiment measures that directly, with no curve.
- *Stated choices are not purchases.* Neither method fixes that.

**What to do on Monday.** Take your last price survey or price test. For the average willingness to pay, compute the low and high ends by hand: multiply the share of people in each price gap by its lower price, then by its upper price. If the published estimate is near one end, or the range is wider than the decision can stand, add prices before you run it again.

### Similar / related work

- [**Price Elasticities in Mixed Logit Demand Models**](2026-12-25-arxiv-price-elasticities-mixed-logit-demand.md) (in this bank) — how logit-type demand models shape price elasticities
- [**The Science of Price Experiments in the Amazon Store**](2026-09-08-amazon-price-experimentation.md) (in this bank) — running price experiments in a large store
- [**Designing Encouragement Experiments under Partial Identification**](2026-12-18-arxiv-designing-encouragement-experiments-partial-identification.md) (in this bank) — designing experiments when the answer is a range

### Jargon buster

- **Willingness to pay** — The highest price at which a person would still say yes.
- **Logit** — A common S-shaped curve for yes/no outcomes.
- **Partial identification** — The data narrow the answer to a range, and more data of the same kind will not shrink it to a point.
- **Sharp bounds** — The narrowest range the data and assumptions allow.
- **Choke price** — A price so high that nobody buys, or so low that everybody does.
