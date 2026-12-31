---
id: arxiv-recal-route-recalibrated-routing-llm-judges
title: "Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget"
source: "arXiv (cs.AI) — Vu, Lei, Zhao, Luo & Huang (Stanford, Google DeepMind, Roblox, Databricks)"
url: "https://arxiv.org/abs/2612.49041"
published: "2026-12"
added: "2026-12-31"
category: llm-genai
tags: [llm-as-judge, model-routing, recalibration, f1-score, content-moderation, budget-constraint, integer-programming, cascades, class-imbalance]
novelty: 3
sourced_via: "full-text fetch"
---

# Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget

**Source:** [arXiv (cs.AI) — Vu, Lei, Zhao, Luo & Huang (Stanford, Google DeepMind, Roblox, Databricks)](https://arxiv.org/abs/2612.49041) · Published 2026-12 · Added 2026-12-31
**Category:** LLMs & Generative AI · **Tags:** `llm-as-judge`, `model-routing`, `recalibration`, `f1-score`, `content-moderation`, `budget-constraint`, `integer-programming`, `cascades`, `class-imbalance`

## TL;DR

When several AI judges differ in price and quality, a router decides which one looks at each item. Most routers aim for average accuracy, although teams report F1. This method, ReCal-Route, optimizes F1 directly under a budget. It then corrects the judge's answer with a small statistical model, at no extra call cost. On 3,788 items from a safety-screening task, it beat the best comparable router by 5.5 to 22.8 F1 points in five of six settings. When the rival routers got the same correction step, much of that lead disappeared.

## 1. Business context

- **The setting.** Content moderation must judge large volumes of items. Most are safe, so a judge can be accurate overall and still miss many violations.
- **The mismatch.** Routers usually maximize average quality per item. F1 combines precision and recall over the whole set, so it cannot be written as an average of fixed per-item scores.
- **The waste.** Judges often return a confidence score along with the label. Using only the raw label throws that information away.

## 2. Technical details

**What gets routed.** A *plan* is one judge, or two judges in sequence. "A and B" calls the second only if the first says unsafe. "A or B" calls it only if the first says safe. Six judges give 66 plans.

**The steps**

- Split items into eight groups using what is known before any call, such as content tags.
- For each plan, fit a simple model (ridge or logistic regression) that predicts the human label from the tags, the judge's label and its confidence. Fit it on other folds of the data to avoid overfitting.
- Assign one plan to each group with an integer program that maximizes F1 within the budget.
- At run time, call the assigned plan, then apply the fitted model and a tuned cutoff to decide.

**The theory.** Under stated assumptions, the gap to the best achievable F1 shrinks as data grow. With perfect knowledge of the probabilities, the correction step can never hurt.

**The test**

- AI-generated 3D content, screened by vision-language judges at an unnamed technology company, with human moderation labels as truth.
- The data deliberately contain far more unsafe items than real traffic.
- 40 random 70/30 splits, three ways of showing the item to the judge, and two kinds of context (six content tags, or CLIP image embeddings).

## 3. Impact — potential & realized

**Realized: average F1 on held-out items, budget of 5.5 cost units per 1,000 items**

| Setting | Rival routers, best of three, as published | The same three plus the correction step | ReCal-Route |
|---|---|---|---|
| Rendered views, tags | 61.1 | 80.3 | 83.8 |
| Rendered views, CLIP | 66.3 | 85.4 | 85.6 |
| Image grid, tags | 66.1 | 80.4 | 84.2 |
| Image grid, CLIP | 72.7 | 85.5 | 85.1 |
| Views plus prompt, CLIP | 71.6 | 77.2 | 77.1 |

The sixth setting (views plus prompt, tags) is left out because no rival found a policy within budget on all 40 splits. A fourth rival rarely found one in any setting.

- **The correction step did much of the work.** It raised F1 in all 15 comparisons at this budget that had results on every split.
- **Routing for F1 still added something with tags,** about 3.6 to 3.8 points in the two complete tag settings. With CLIP context the methods were close to level.
- **Without the correction,** the paper's own router scored 65.1 to 72.9.
- **Cost.** On the image grid with CLIP, the best corrected rival scored 0.4 points higher but cost about 6% more.

**Potential.** The correction can be added to any judge whose confidence and context you already store.

**Limits**

- The theory assumes that training and live data look the same.
- The authors found that some plans nearly dominated the rest, with higher F1 and lower cost. They removed those from the comparison, leaving 20 plans, so that there was a trade-off to study.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — the router is clever, but the cheap correction is the real find

**Why it scores a 3.** Optimizing F1 with a cutoff is established, and so is recalibration. Combining them with budgeted routing is new and tidy.

**Read the setup before buying a router.** The authors dropped the plans that were both better and cheaper, because with them "routing reduces to picking the best". That is an honest sentence and an important one. In many shops, picking the best is the answer.

**Where I would be careful**

- *Rivals with the correction tuned their cutoff for accuracy, not F1.* Part of the remaining gap may come from that choice and not from the routing. The paper says the comparison reflects both.
- *F1 depends on how common violations are.* The test data oversample them. Scores and cutoffs will not carry over to live traffic as they stand.
- *No confidence intervals* accompany the averages over 40 splits.

**What to do on Monday.** Take a few hundred items with both a human label and your judge's label and confidence. Fit a logistic regression for the human label on judge label, confidence and two or three context fields. Choose the cutoff that maximizes the metric you report, on held-out data that matches live prevalence. Compare with the raw judge before you consider a second model.

### Similar / related work

- [**Label-Free Corrections for Embedding Routers and Decision Models**](2026-12-14-arxiv-label-free-corrections-embedding-routers.md) (in this bank) — correcting routers when labels are missing
- [**Policy Learning via Active Preference Collection with Applications to AI Prompt Routing**](2026-11-30-arxiv-active-preference-collection-llm-prompt-routing.md) (in this bank) — learning a routing policy from collected preferences
- [**Benchmarking Calibration Methods for Prevalence Estimation from Imperfect Classifiers**](2026-12-30-arxiv-benchmarking-calibration-prevalence-imperfect-classifiers.md) (in this bank) — correcting totals, where this paper corrects single decisions

### Jargon buster

- **Router** — A rule that decides which model handles each request.
- **Cascade** — Calling a second model only when the first gives a certain answer.
- **F1 score** — A single number that balances precision (how many flags are right) and recall (how many violations are caught).
- **Recalibration** — Fitting a small model that turns another model's outputs into better probabilities.
- **Cross-fitting** — Predicting each data fold with a model trained on the other folds.
