---
id: arxiv-genai-customer-service-automation-augmentation-field-evidence
title: "Generative AI and Customer Service Performance: Field Evidence from Automation and Augmentation at Scale"
source: "arXiv (cs.HC) — Pimentel, de Paiva & Junior (Sem Parar Corpay)"
url: "https://arxiv.org/abs/2612.45694"
published: "2026-12"
added: "2026-12-30"
category: experimentation-causal
tags: [interrupted-time-series, fixed-effects, observational-study, customer-service, ai-copilot, chatbot-containment, recontact, window-sensitivity, wild-bootstrap]
novelty: 2
sourced_via: "full-text fetch"
---

# Generative AI and Customer Service Performance: Field Evidence from Automation and Augmentation at Scale

**Source:** [arXiv (cs.HC) — Pimentel, de Paiva & Junior (Sem Parar Corpay)](https://arxiv.org/abs/2612.45694) · Published 2026-12 · Added 2026-12-30
**Category:** Experimentation & Causal Inference · **Tags:** `interrupted-time-series`, `fixed-effects`, `observational-study`, `customer-service`, `ai-copilot`, `chatbot-containment`, `recontact`, `window-sensitivity`, `wild-bootstrap`

## TL;DR

A Brazilian tolls-and-payments company looked at two generative AI launches: a customer chatbot and an assistant for its phone operators. More chats ended without a human after the chatbot launch, but the estimated jump depended on the window. It was about 7 points with 31 or 45 days on each side, and a non-significant 2 points with 90. Operators had slightly fewer repeat calls in months when they used the assistant. Handling time and satisfaction showed no significant link. Neither study was randomized, and the authors do not claim cause and effect.

## 1. Business context

- **Two ways to use AI in support.** One talks to customers directly (automation). The other helps an employee who stays in charge (augmentation).
- **The question.** How is each linked to service performance inside the same company?
- **The measures.** Chats that end without a human ("containment"), repeat calls for the same reason, handling time, and customer satisfaction. The authors stress that neither containment nor the absence of a repeat call proves the problem was solved.

## 2. Technical details

**Study 1: the chatbot, before and after**

- The data are one containment rate per day, up to 90 days on each side of the launch.
- One analysis compares averages over five windows. Another fits an interrupted time series, which allows for the existing trend and the day of the week.
- There was no control group.

**Study 2: the operators' assistant**

- The panel has 5,611 operator-months for 1,219 operators at two outside providers, over 12 months. Models use 3,867 to 4,841 of them.
- "Used the assistant" means at least one logged use in the month.
- Each operator is compared with themselves across months, after removing what was common to their provider that month.
- A second version adjusts for case volume and the previous month's performance.

## 3. Impact — potential & realized

**Realized: chatbot containment**

| Days on each side | Difference in averages | Estimated jump at launch (95% interval) |
|---|---|---|
| 7 | +5.4 points | not estimated |
| 14 | +5.3 | not estimated |
| 31 | +4.2 | +7.1 (5.7 to 8.6) |
| 45 | +2.6 | +7.3 (5.8 to 8.9) |
| 90 | +2.5 | +2.2 (−1.3 to 5.6) |

Containment averaged about 69–70% before launch and 72–75% after.

**Realized: months with the assistant (adjusted model)**

| Outcome | Difference |
|---|---|
| Repeat call within 24 hours | −0.51 points |
| Repeat call within 7 days | −0.65 points |
| Repeat call within 30 days | −1.03 points |
| Customer satisfaction | −0.25 points, not significant |
| Handling time | +7 seconds, not significant |

**Limits stated by the authors**

- Other changes around the launch could explain the chatbot result.
- Operators chose whether to use the assistant, and the measure does not show how much they used it or on which calls.
- The five outcomes in Study 2 were not adjusted for multiple testing.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 2/5 — ordinary methods, unusually candid window table

**Why it scores a 2.** The designs are standard and cannot settle the question. It earns its place because it prints every window instead of picking one.

**The window is the lesson.** Someone presenting the 45-day chart would say "+7 points". Someone presenting 90 days would say "no clear jump". Both follow the usual recipe. In the 90-day window the pre-launch days were far more variable, which hints that something else happened earlier.

**Where I would be careful**

- *Months of use are not random.* An operator may use the tool more in calm months, and calm months may bring fewer repeat calls.
- *The authors work for the company* that built both tools.
- *Containment can rise for bad reasons.* People also leave a chatbot because they give up.

**What to do on Monday.** Before a before/after readout, write down the window and the reason for it. Then show the estimate for three others next to it. For the next rollout, stagger the start across teams so there is a comparison group.

### Similar / related work

- [**Interrupted time series analysis with quantile regression: A practical guide to evaluating intervention effects across the outcome distribution**](2026-12-04-arxiv-interrupted-time-series-quantile-regression-guide.md) (in this bank) — a guide to the same kind of design
- [**Proportion Outcomes in Interrupted Time Series Analysis: Why Both Boundedness and Autocorrelation Matter**](2026-10-26-arxiv-proportion-outcomes-interrupted-time-series.md) (in this bank) — why a daily percentage needs extra care
- [**Generative AI at Work**](https://arxiv.org/abs/2304.11771) — an earlier study of AI assistance for support agents, which the authors compare with

### Jargon buster

- **Containment** — The share of chatbot conversations that end without passing to a person.
- **Interrupted time series** — Comparing the level and trend of a measure before and after a known date.
- **Fixed effects** — Comparing each unit with itself, so stable differences between units drop out.
- **Recontact** — A repeat call from the same customer for the same reason.
