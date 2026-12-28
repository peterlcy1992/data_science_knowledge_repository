---
id: meta-counterfactual-friction-risk-systems
title: "The Friction You Never See: Counterfactual Friction in an Adversarial System"
source: "Analytics at Meta — Inzelberg & Gershon (Meta Fintech Data Science)"
url: "https://medium.com/meta-analytics/the-friction-you-never-see-counterfactual-friction-in-an-adversarial-system-5e57217a3bce"
published: "2026-12-18"
added: "2026-12-28"
category: product-analytics
tags: [fraud, risk, false-positives, counterfactual, guardrail-metrics, metric-design, experimentation, payments, ads, decision-science]
novelty: 3
sourced_via: "full-text fetch"
---

# The Friction You Never See: Counterfactual Friction in an Adversarial System

**Source:** [Analytics at Meta — Inzelberg & Gershon (Meta Fintech Data Science)](https://medium.com/meta-analytics/the-friction-you-never-see-counterfactual-friction-in-an-adversarial-system-5e57217a3bce) · Published 2026-12-18 · Added 2026-12-28
**Category:** Product Analytics & Metrics · **Tags:** `fraud`, `risk`, `false-positives`, `counterfactual`, `guardrail-metrics`, `metric-design`, `experimentation`, `payments`, `ads`, `decision-science`

> Fetching note: the Medium page returned 403; the full post text was read from the publication's RSS feed. The formulas and a chart are images and did not come through, so they are described here from the surrounding text.

## TL;DR

A fraud system's misses show up as unpaid bills. Its false alarms show up as nothing: the good customer just leaves. Meta's ads-payments team describes how it puts a running price on those false alarms. It multiplies three things for each risk action: the chance the customer was good, what they would have spent, and the share of that spend the action removes. A small, always-on experiment on borderline cases supplies the parts that need a counterfactual. The post gives no results in numbers.

## 1. Business context

- **The setting.** Many Meta advertisers pay after their ads run. Some of that is never paid; Meta calls this *leakage*. Risk controls (blocks, holds, spending limits, verification) reduce it.
- **The invisible cost.** The same controls hit legitimate businesses. The post calls this *regrettable friction*: a campaign that stops and customers never reached.
- **Why it matters for decisions.** If only leakage is measured, every new rule looks like a win.
- **What teams usually do.** They rely on appeals, complaints and manual reviews, which only capture customers who push back.

## 2. Technical details

**The metric.** Over a chosen time window, sum across every risk action:

*(chance the customer was good) × (what they would have spent) × (share of that spend the action removes)*

| Part | Where it comes from | Data |
|---|---|---|
| Chance the action hit a good customer | Comparing similar accounts that got different decisions | Scarce and noisy |
| Share of spend removed | The same comparison; a hard block removes all of it, a verification step much less | Scarce and noisy |
| Spend without the action | Spend of comparable customers | Plentiful |

- Splitting the metric this way lets a small experiment price every action in the system. The team says it "materially narrowed" the metric's uncertainty compared with the previous version.
- A customer hit several times is capped at what they would have spent, so friction is not counted twice.

**The experiment.** It runs continuously on borderline cases, with outcomes weighted to reflect how decisions were made. It is kept to the smallest size that still gives reliable estimates.

**Why a plain A/B test is not enough**

1. Once you block someone, you no longer see what they would have done.
2. The control group must stay small so it does not open a door to bad actors.
3. Bad actors probe for predictable test groups.
4. Payment outcomes take weeks to become final.
5. An average effect does not price each type of action.

**What it feeds.** Detection models retrain on a schedule behind an offline gate. Hand-written rules are retired once models cover the same pattern. Anomaly detectors watch early signals because leakage takes weeks to appear in full.

## 3. Impact — potential & realized

**Realized.** The three automation pieces are described as running in production. The post reports no friction totals, error rates, experiment sizes or before/after figures.

**Potential.** With leakage and friction in the same currency, choosing between a block, a hold and a verification step becomes an optimization rather than a judgement call.

**Trade-offs stated by the authors.** A short window matches what the experiment can measure; a longer one captures lasting damage but needs more assumptions. Every change to the design restarts the wait for outcomes to mature.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a clear, reusable metric design; the evidence is missing

**What is worth copying.** The split. Teams often try to estimate "revenue lost to false positives" in one go and get a uselessly wide range. Here the expensive experimental data are spent only on the parts that need them.

**Where I would be careful**

- *Borderline is not typical.* The experiment covers accounts near the decision line. Pricing a block far from that line means extrapolating, and the post does not show how well that holds.
- *Multiplying hides correlation.* If the accounts most likely to be wrongly blocked are also unusually large or small spenders, the parts must be estimated within fine segments or the total will be biased.
- *Friction beyond money.* Spend is the yardstick, so harm to tiny advertisers counts for very little.
- *No numbers.* Take the "narrowed uncertainty" claim as a direction, not a size.

**What to do on Monday.** List your risk or moderation actions and write down, for each, what share of a good user's activity it removes. If nobody knows, that is the first small experiment to run.

### Similar / related work

- [**The ML Flywheel: How We Continually Improve Our Models to Reduce Card Testing**](2026-09-06-stripe-ml-flywheel-card-testing.md) (in this bank) — the detection side of payment fraud
- [**Automating Risk Model Retrain Loop with Agentic Skills**](2026-09-17-coinbase-agentic-risk-model-retrain-loop.md) (in this bank) — automated retraining for risk models
- [**Leveraging Graph Technology for Real-Time Fraud Detection and Prevention at Booking.com**](2026-08-30-booking-graph-fraud-detection.md) (in this bank) — catching bad actors through their connections

### Jargon buster

- **False positive** — A good customer wrongly flagged as bad.
- **Counterfactual** — What would have happened without the action.
- **Leakage (here)** — Ads delivered but never paid for.
- **Holdout** — A small group deliberately left untreated so you can compare.
- **Chargeback** — A payment reversed by the cardholder's bank.
- **Calibration drift** — When a model's scores stop matching real-world rates over time.
