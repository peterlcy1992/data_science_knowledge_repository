---
id: booking-measuring-hypothesis-quality
title: "A problem well-defined is half solved: Measuring Hypothesis Quality at Booking.com"
source: "Booking.com ML & DS Blog"
url: "https://booking.ai/a-problem-well-defined-is-half-solved-measuring-hypothesis-quality-at-booking-com-a85e845178a3"
published: "2026-09"
added: "2026-12-04"
category: experimentation-causal
tags: [experimentation-platform, hypothesis-quality, a-b-testing, llm-checker, experimentation-culture, metric-design, booking]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "catalog.json backlog (Booking.com blog feed)"
---

# A problem well-defined is half solved: Measuring Hypothesis Quality at Booking.com

**Source:** [Booking.com ML & DS Blog](https://booking.ai/a-problem-well-defined-is-half-solved-measuring-hypothesis-quality-at-booking-com-a85e845178a3) · Published 2026-09 · Added 2026-12-04
**Category:** Experimentation & Causal Inference · **Tags:** `experimentation-platform`, `hypothesis-quality`, `a-b-testing`, `llm-checker`, `experimentation-culture`, `metric-design`, `booking`

*Full text read from the blog's RSS feed (the page itself returned HTTP 403); a score-mapping table shown as an image was not available.*

## TL;DR

Booking.com added an LLM-based **Hypothesis Quality Score** (0–3, advisory) to its in-house experimentation platform. It checks each hypothesis for five components — prior evidence, the change, target audience, expected user response, observable metrics — and gives feedback in about 10 seconds at experiment creation. Since launch, the share of product-improvement experiments with an "Excellent" hypothesis rose from 62% to almost 90% (88%). Booking explicitly says this shows better documentation, not proof of better decisions.

## 1. Business context

- A well-powered, statistically clear A/B test can still leave teams unsure what to do if the hypothesis never stated the problem, the reasoning or the decision criteria.
- Hypotheses that record only an implementation ("make the button rounded to increase conversion") are hard for other teams, or AI systems, to find, compare or reuse. Hypotheses that record theory and expected behaviour become a searchable map of what has been learned.
- Booking's earlier posts covered experimentation quality and scaling it; coaching and manual reviews could not keep up with experiment volume, so they needed a lightweight, automatic mechanism.

## 2. Technical details

- **Template.** "Based on [previous evidence] we think [theory]. We believe we can [outcome] by changing [implementation] for [target group]. We know this hypothesis is supported if they will [new behaviour] and we see [effect on metrics]. We do this because of [motivation]." It also encourages linking immediate behavioural metrics to more distant outcomes.
- **Score.** An LLM marks each of five pillars present or missing; the count maps to a 0–3 score. The score attaches to the hypothesis, not the author, and does not judge the idea or prioritise experiments.
- **Platform integration.**
  - In the experiment-creation form, a lightweight LLM evaluates the text (≈10 s on average) and highlights failed pillars.
  - The platform's "Quality Tab" lists violations with explanations and fixes.
  - A dashboard flags weak hypotheses for embedded **experimentation ambassadors** in each product track, who coach locally.
- **Design choices.** Advisory only; paired with education and human review; deliberately **no automatic rewrites**, so teams have to think rather than accept better-looking text.
- **Evaluation.** The platform logs all hypothesis text, so the score was backfilled for historical experiments to validate the framework and measure change after rollout.

## 3. Impact — potential & realized

**Measured.**
- Share of product-improvement experiments with an "Excellent" score: **62% → almost 90%** (88% in the discussion); 9 of 10 new hypotheses meet at least four of five pillars.
- Pillar inclusion: **Expected User Response +14 pp**, **Observable Metrics +13 pp**.

**Booking's own caveats.** The checker does not assess strategic value or experimental design; the 62% → 88% rise does not prove better product decisions; teams might optimise for the score, which is why it stays advisory.

**Potential.** Pre-registered expected responses and metrics guard against goalpost-shifting and let tooling recommend metrics. A corpus of structured hypotheses supports an "experiment improvement loop" where LLMs synthesise historical learnings and surface relevant past insights for new ideas.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Small idea, well placed: an LLM lint check on the experiment's reasoning

Hypothesis templates are old; putting an LLM checker in the creation form, scored per pillar and backfilled historically, is a cheap and replicable move for any in-house platform. The candour about what the metric does *not* show is a model for how to report such interventions. What's missing: no comparison group (the rise could partly be secular), no agreement rate between the LLM checker and human reviewers, and no link yet between hypothesis quality and downstream outcomes such as decision reversals or metric-shopping. The most valuable long-run payoff is probably the searchable, structured hypothesis corpus, which matters for meta-analysis and for priors.

### Similar / related work

- [**Scaling Experimentation Quality at Booking.com**](2026-09-16-booking-scaling-experimentation-quality.md) (in this bank) — the earlier post this builds on: quality metric, Quality Tab and ambassador model.
- [**Augmented Hypothesis Testing with Persona-Based LLM Simulations**](2026-09-25-amazon-ppi-persona-llm-ab-testing.md) (in this bank) — another use of LLMs in the experimentation workflow, there to simulate outcomes rather than check hypotheses.
- [**When Can You Ship on Offline Evals Alone?**](2026-12-03-spotify-when-can-you-ship-on-offline-evals-alone.md) (in this bank) — Spotify on decision criteria for shipping; complements Booking's push to state them up front.

### Jargon buster

- **Hypothesis (in A/B testing)** — the stated belief about what a change will do, for whom, and how you'd know.
- **Goalpost-shifting** — choosing success metrics after seeing results; pre-defining metrics prevents it.
- **Experimentation ambassador** — a person embedded in a product team who coaches good experimentation practice locally.
- **Backfill** — computing a new metric retroactively over historical records.
