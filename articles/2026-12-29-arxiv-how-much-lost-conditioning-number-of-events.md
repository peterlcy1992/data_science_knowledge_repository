---
id: arxiv-how-much-lost-conditioning-number-of-events
title: "How much is lost by conditioning on the number of events?"
source: "arXiv (stat.ME) — He & Yan (Inner Mongolia University of Technology)"
url: "https://arxiv.org/abs/2612.40759"
published: "2026-12"
added: "2026-12-29"
category: statistical-modeling
tags: [fishers-exact-test, conditional-logistic-regression, rare-events, meta-analysis, odds-ratio, fisher-information, matched-pairs, theory]
novelty: 4
sourced_via: "full-text fetch"
---

# How much is lost by conditioning on the number of events?

**Source:** [arXiv (stat.ME) — He & Yan (Inner Mongolia University of Technology)](https://arxiv.org/abs/2612.40759) · Published 2026-12 · Added 2026-12-29
**Category:** Statistical Modeling · **Tags:** `fishers-exact-test`, `conditional-logistic-regression`, `rare-events`, `meta-analysis`, `odds-ratio`, `fisher-information`, `matched-pairs`, `theory`

## TL;DR

Fisher's exact test, McNemar's test and conditional logistic regression all treat the total number of events as known. That throws away some information, and statisticians have long argued about how much. This paper gives a simple ceiling: the share lost is never more than the largest risk in the group. For rare events that is almost nothing. It also means that studies with no events can be left out of a combined analysis at almost no cost, unless you are willing to assume something about the underlying risks.

## 1. Business context

- **Where this comes up.** You compare a rare outcome, such as fraud, an outage or a serious side effect, across many markets, hospitals or trials. Many of them record no events at all.
- **The dilemma.** Standard conditional methods give those groups zero weight. In a well-known set of 48 trials of the diabetes drug rosiglitazone, 25 had no cardiovascular death, so 9,373 of 29,818 patients do not count.
- **The debate.** Some published advice calls dropping them standard practice. Other papers say such methods should no longer be used.

## 2. Technical details

**The setting.** Each group (a trial, a market, a matched pair) has its own unknown baseline risk. The treatment effect, measured as an odds ratio, is assumed to be the same in all of them. Conditioning on the number of events makes the unknown baselines drop out.

**The result.** The share of information about the effect that is lost is at most:

- the largest individual risk in the group
- and also c/(n + c), where n is the group size and c depends only on the odds ratio between the highest and lowest risk. For an odds ratio of 2, c is 1/8.

It holds for any group size, any covariates and any baseline risk, with no large-sample approximation. A trial with 200 patients and an odds ratio between ½ and 2 loses at most 1 part in 1,601.

**The intuition.** For any effect size, some baseline risk would produce the same expected number of events. So the total says almost nothing about the effect. Only the shape of its distribution carries a hint, and one observation of a total reveals little about shape.

**The exception.** The total becomes informative if you assume something about the baselines, for example that they are drawn from a common distribution.

## 3. Impact — potential & realized

**Realized: groups with no events versus information lost (odds ratio of 2)**

| Control risk | 100 people per arm: groups with no events | Information lost |
|---|---|---|
| 0.1% | 74.1% | 0.00015% |
| 1% | 5.0% | 0.0015% |
| 20% | 0.0% | 0.023% |

- **The two move in opposite directions.** The more groups have no events, the less is lost by ignoring them.
- **Rosiglitazone.** Conditioning loses at most 0.14% of the information in the 48 trials at the estimated odds ratio of 1.66.
- **Matched pairs lose the most.** McNemar's test can lose up to 5.72% at an odds ratio of 2.

**Realized: when zero-event studies do add something.** In an example with 204 patients per study and baselines assumed to share a common distribution, the gain is at most 0.06% if every study splits patients 3 to 1. It is 25% if half the studies split 3 to 1 and half 1 to 3. That extra comes from comparing studies with each other, which randomization does not protect.

**Potential.** The authors conclude that zero-event studies can be left out when one common odds ratio is estimated and nothing is assumed about baseline risks. If adding them makes the estimate noticeably more precise, the gain comes from an assumption or a correction, and the report should say so.

**Scope.** The results concern the odds ratio, under a model where the effect is the same in every group.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a short, usable answer to an old argument

**Why it scores a 4.** The question is decades old. A bound this simple, with no conditions attached, is something a working analyst can remember: *you lose at most the largest risk*.

**What it changes in practice.** If a tool offers a "continuity correction" (adding half an event to empty cells) so that zero-event groups can count, be suspicious of any precision it adds. The data did not supply it.

**Where I would be careful**

- *Odds ratios only.* If you care about the *difference* in risk, a market with 10,000 users and no incidents on either side is informative: it shows the difference there is small. This result does not say to ignore it.
- *A common effect is a strong assumption.* If the effect varies between groups, information is no longer the only issue.
- *This is about efficiency, not test behaviour.* Fisher's exact test is still conservative in small samples, for a separate reason the authors mention.

**What to do on Monday.** Find an analysis where you pooled rare events across segments. Run it with and without the zero-event segments. If the interval changes noticeably, find out which assumption did that.

### Similar / related work

- [**On the Validity of Fisher Randomization Tests under the Weak Null**](2026-11-20-arxiv-fisher-randomization-test-weak-null-binary.md) (in this bank) — when Fisher's exact and McNemar's tests are valid for an average effect of zero
- [**How Different are Different Differences-in-Differences? A Large-Scale Meta-Analysis**](2026-10-30-arxiv-did-meta-analysis-twfe-negative-weights.md) (in this bank) — another case where a theoretical worry proves small in practice

### Jargon buster

- **Conditioning** — Treating a quantity as fixed and known, so the analysis only uses what varies given that quantity.
- **Odds ratio** — How the odds of an event differ between two groups. For rare events it is close to the ratio of risks.
- **Fisher information** — A measure of how precisely the data can pin down a quantity.
- **Nuisance parameter** — An unknown you do not care about but must deal with, here each group's baseline risk.
- **McNemar's test** — A test for matched pairs that uses only the pairs with different outcomes.
