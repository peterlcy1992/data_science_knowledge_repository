---
id: arxiv-specification-search-remotely-sensed-weather
title: "Cloudy With A Chance of Significance: Specification Search and the Illusion of Exogeneity in Remotely Sensed Weather Data"
source: "University of Arizona / Cornell / World Bank (arXiv econ.EM, Michler, Josephson, Agme & Kilic)"
url: "https://arxiv.org/abs/2612.03305"
published: "2026-12"
added: "2026-12-07"
category: experimentation-causal
tags: [instrumental-variables, exclusion-restriction, weak-instruments, specification-search, selective-inference, rainfall, remote-sensing, fixed-effects, out-of-sample-validation, llm-literature-review]
novelty: 4
sourced_via: "full-text fetch"
discovered_via: "backlog stub (catalog.json)"
---

# Cloudy With A Chance of Significance: Specification Search and the Illusion of Exogeneity in Remotely Sensed Weather Data

**Source:** [University of Arizona / Cornell / World Bank (arXiv econ.EM, Michler, Josephson, Agme & Kilic)](https://arxiv.org/abs/2612.03305) · Published 2026-12 · Added 2026-12-07
**Category:** Experimentation & Causal Inference · **Tags:** `instrumental-variables`, `exclusion-restriction`, `weak-instruments`, `specification-search`, `selective-inference`, `rainfall`, `remote-sensing`, `fixed-effects`, `out-of-sample-validation`, `llm-literature-review`

## TL;DR

Rainfall is a favourite instrumental variable because weather is set outside the economy, but researchers choose which satellite product and which rainfall metric to use. The authors run 2,016 first-stage regressions (14 metrics × 6 remote-sensing products × 2 outcomes × 6 African countries × 2 specifications) on 54,237 LSMS-ISA household-year observations. Adding household fixed effects cuts the share of significant first stages from ≈80% to ≈42%, and the share passing a conservative weak-IV test (F = 23) from 52% to 7.5%. Searching across 84 candidate instruments raises first-stage strength in training data, but with household FEs those gains largely vanish out of sample.

## 1. Business context

- Rainfall IVs are used to identify effects on agricultural output, income, growth, conflict, migration, health, democracy and more. The authors argue that weather is **external** (set outside the system) but not necessarily **exogenous** (uncorrelated with the error term), following Deaton (2010).
- Two concerns: (1) **exclusion-restriction violations**: if rainfall instruments for many different endogenous variables, each one is a possible alternative path to the outcome; (2) **selective inference**: with many products and metrics, a researcher can try several and report the one with the strongest first stage.
- The same issue arises well beyond economics. Any "naturally occurring" instrument or external shock (weather, holidays, outages, geographic rollouts) that analysts measure in many ways and pick by first-stage strength faces it.
- Funded by the World Bank LSMS and Knowledge for Change Program; a pre-analysis plan was filed on OSF. The authors state that only the specification charts were in the original plan; the other analyses and graphical summaries are exploratory.

## 2. Technical details

- **LLM literature review.** OpenAlex query (economics/econometrics/finance, English) → 4,191 candidate papers. 439 (~10%) were human-labelled and used to supervise-fine-tune GPT-4.1 (70/10/20 train/dev/held-out split). The model answers ten hierarchical queries per paper. Held-out: 97% accuracy (85/88), 97% sensitivity (35/36), 96% specificity (50/52). Variable extraction is weaker: mean semantic similarity to human labels was 0.75 for endogenous variables and 0.67 for rainfall instruments. The model flagged 187 rainfall-IV papers among the 3,752 unlabelled ones; together with 175 human-labelled papers, that gives 362 papers and 400 instrument–endogenous-variable links. Variable names were grouped into categories with Qwen3 classifier/reranker models.
- **What the literature does.** Most common instruments: total rainfall (95 links), mean rainfall (62), deviations from normal (47), variability/volatility (45). Most common instrumented variables: income/income shocks (56), environment/climate/natural resources (47), agricultural production/inputs/land (41), macro growth/volatility (38). The same metric instruments many variables, and many metrics instrument the same variable. Even the same author groups switch metrics across papers (e.g. Miguel et al. 2004 vs Brückner & Ciccone 2011).
- **Weather data.** Six daily products with at least 30 years of history: ARC2, TAMSAT, CHIRPS (satellite + gauge), ERA5, MERRA-2 (reanalysis), CPC (gauge interpolation). 14 metrics: mean/median daily rainfall, total seasonal rainfall, variance, skewness, deviation in total (mm and z-score), rainy days, dry days, share of rainy days and their deviations, and the longest dry spell. That gives 84 candidate instruments.
- **Products disagree.** For example, in Nigeria ARC2/CHIRPS/CPC show rain on about half of growing-season days, while ERA5/MERRA-2 show rain on roughly 90% or more. Which product is "wetter" also varies by country.
- **Household data.** 27 LSMS-ISA waves (Ethiopia, Malawi, Niger, Nigeria, Tanzania, Uganda; 2008–2022), restricted to agricultural households. Outcomes: primary-cereal yield (kg/ha) and value of crop production (2015 USD/ha).
- **First-stage models.** Y_ht = α_t + βR_ht + u_ht (year FE) vs adding household FE γ_h. One rainfall variable at a time; SEs clustered by household. Relevance is checked against |t| = 1.96 and |t| = 4.81 (F = 23, the conservative Olea–Pflueger effective-F critical value).
- **Search simulation.** Enumeration areas are randomly assigned to five folds (4 train / 1 held-out). The simulated researcher sees the first K of 84 randomly ordered candidates (K = 1…84), picks the one with the largest training partial correlation, and evaluates it on the held-out fold. Totals: 100 splits × 20 orderings, 864,000 partial correlations, and 403,200 regressions (estimates reused across orderings).

## 3. Impact — potential & realized

**Measured.**
- *Relevance vs heterogeneity:* with year FE only, ≈80% of first stages are significant and 52% pass F = 23 (about two-thirds in Ethiopia and Malawi). With household FE, these fall to ≈42% and 7.5%. The paper reports that fewer than 5% pass in Ethiopia, Niger, Nigeria and Tanzania, and adds that "no regression meets the threshold" there. Which country or countries this refers to is unclear. With the Staiger–Stock F = 10 rule, the pass rate falls from almost 70% to barely 20%.
- *Why it drops:* in paired regressions, adding household FE raised SEs in 99% of cases and shrank coefficients in 69%. In 82%, the |t| fell (more than SE inflation alone would explain). Bootstrap tests show coefficient changes are frequently significant, with some sign reversals. Spatially adjusted SEs lower significance further in every country.
- *Substitutability:* swapping product changes significance conclusions in 30% of matched comparisons with year FE and 43% with household FE. Swapping metric changes them in 29% vs 32%. CPC vs ERA5 rises from 28% to 56%. Mean vs total rainfall disagree only 10–11% of the time, while mean rainfall vs rainy days disagree 25% → 44%. In one Uganda/ARC2 example, total rainfall and rainy days are negative and significant with year FE, then positive and significant with household FE.
- *Specification search:* in Niger (crop quantity, year FE), the training partial correlation rises from 0.12 at K = 1 to 0.28 at K = 84, and the held-out value at K = 84 is 0.27, so the gain persists. With household FE, training rises from 0.04 to 0.14, but held-out stays at 0.04. The authors say the same pattern "generally holds" across countries and outcomes.

**Authors' conclusion and guidance.** Search gains are largest and most reproducible exactly where exogeneity is most doubtful. Researchers should justify the metric and product, show robustness to alternatives and to household heterogeneity, and account for spatial dependence. "Selecting the instrument with the strongest first stage is not a substitute for establishing a credible identification strategy."

**Stated limits.** The Sankey analysis does not show that any paper engaged in specification search or violated the exclusion restriction. The second stage is left undefined. The drop in t-statistics could partly reflect lost identifying variation. Most of the graphical analysis is exploratory relative to the pre-analysis plan.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A measurement audit of a beloved instrument, with an out-of-sample test for p-hacking that others can reuse

Critiques of rainfall IVs are not new (e.g. Sarsons, Mellon's 289-paper review). What is new is the scale: an LLM-assisted 4,191-paper census, a full product × metric × specification grid, and especially the train/held-out "search for the best instrument" simulation. That simulation turns a vague worry about forking paths into a measurable quantity: how much first-stage strength comes from selection rather than signal. The relevance–exogeneity trade-off (household FE kills the first stage) is the key result. For a data scientist, the reusable pattern is broader than weather: whenever you build an instrument or a "natural experiment" feature from data you can measure many ways (outage minutes, campaign exposure, weather, distance), report the whole specification curve, and score the selected variant on held-out geography before trusting it. Absent that, a strong F-stat may reflect the search rather than the instrument.

### Similar / related work

- [**Valid Inference After Control Selection in Difference-in-Differences**](2026-10-22-arxiv-valid-inference-did-control-selection.md) (in this bank). The same selection-then-inference problem in DiD: choosing controls by pre-treatment fit breaks naive CIs. That paper gives a formal selective-inference fix, where this one gives a held-out-validation diagnostic.
- [**Instrumental variables with treatment clusters**](2026-11-13-arxiv-instrumental-variables-treatment-clusters.md) (in this bank). Another look at how analyst coding choices (here, clustering treatments) change what an IV identifies, with testable conditions in a university-admissions application.
- [**Inference After Coding Agents**](2026-11-18-arxiv-inference-after-coding-agents-selective-replay.md) (in this bank). Forking-paths and selective inference when the analyst is an AI agent exploring many specifications.

### Jargon buster

- **Instrumental variable (IV)**: a variable that shifts the treatment but affects the outcome only through that treatment. It lets you estimate causal effects despite confounding.
- **Exclusion restriction**: the assumption that the instrument has no other path to the outcome. It cannot be tested directly.
- **First stage / relevance**: the regression of the endogenous variable on the instrument. A weak first stage (low F) makes IV estimates biased and unreliable.
- **Effective F (Olea–Pflueger)**: a weak-instrument test statistic that stays valid with heteroskedastic or clustered errors. The authors use a conservative critical value of 23 instead of the rule-of-thumb 10.
- **Specification search / selective inference**: trying many plausible model or variable choices and reporting the best-looking one, which makes standard p-values and F-stats over-optimistic.
- **Household fixed effects**: a separate intercept per household, which removes everything about it that does not change over time (location, soil, experience).
- **Partial R² / partial correlation**: how much of the outcome's remaining variation the instrument explains after the fixed effects are removed.
