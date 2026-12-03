---
id: arxiv-did-neighbourhood-interference-cross-section-dependence
title: "Difference-in-Differences with Neighbourhood Interference and Cross-Section Dependence"
source: "University of Padua (arXiv econ.EM)"
url: "https://arxiv.org/abs/2612.04003"
published: "2026-12"
added: "2026-12-03"
category: experimentation-causal
tags: [difference-in-differences, staggered-adoption, spillovers, interference, inverse-probability-weighting, network-hac, sup-t-bootstrap, spatial-dependence, policy-evaluation]
novelty: 3
sourced_via: "full-text fetch"
---

# Difference-in-Differences with Neighbourhood Interference and Cross-Section Dependence

**Source:** [University of Padua (arXiv econ.EM)](https://arxiv.org/abs/2612.04003) · Published 2026-12 · Added 2026-12-03
**Category:** Experimentation & Causal Inference · **Tags:** `difference-in-differences`, `staggered-adoption`, `spillovers`, `interference`, `inverse-probability-weighting`, `network-hac`, `sup-t-bootstrap`, `spatial-dependence`, `policy-evaluation`

## TL;DR

Ciaccio and Tosetti extend staggered difference-in-differences (DiD) to settings where a unit's outcome responds to its neighbours' treatment and where residual shocks stay correlated across units even after spillovers are modelled. They identify four parameters: the direct effect without spillovers, the joint effect with spillover exposure, and spillover effects on treated and on never-treated units. These are estimated with a **double inverse-probability-weighting** (double-IPW) estimator, with **network-HAC** standard errors and a sup-t bootstrap for simultaneous bands. Applied to Pay-As-You-Throw waste pricing in Emilia-Romagna, adopting municipalities cut residual waste by 70–94 kg per capita, while untreated neighbours saw 18–36 kg more, consistent with "waste tourism."

## 1. Business context

Standard DiD assumes SUTVA: a unit's outcome depends only on its own treatment. In geographic rollouts (municipal policy, regional pricing, store or market launches), effects leak across borders. Treated units then pick up spillovers, and untreated neighbours are no longer clean controls, so the usual ATT is not identified and conventional estimators are inconsistent. A second, separate problem: even after modelling spillovers, outcomes of nearby units share shocks (weather, health-care supply, pollution diffusion). Ignoring this can make inference invalid. Prior DiD-with-interference work either assumes parametric exposure mappings in two-way fixed effects, covers two periods, or targets exposure-specific effects (Xu, 2026a/b; Butts, 2024; Fiorini et al., 2024; Huber, 2026).

## 2. Technical details

- **Estimands (per cohort g, period t).** ATT₀(g,t), the direct effect with no spillover exposure. ATT_S(g,t), the joint effect of own treatment plus exposure. AST(g,t) = ATT_S − ATT₀, the incremental spillover on treated units. ASN(t), the spillover on never-treated units from the first adoption onward. All are defined for the whole cohort or never-treated population, regardless of realised exposure. The baseline is the period **before the first adoption**, because early adopters can affect later cohorts before they are treated.
- **Identification.** Two conditional parallel-trends assumptions. (1) Untreated, unexposed outcome changes match between each cohort and never-treated units. (2) Changes from the common baseline match between ever-exposed and never-exposed units within each cohort and within the never-treated. The authors note that pre-period data cannot test the post-treatment restrictions involving treated or exposed potential outcomes.
- **Double-IPW.** First, Callaway–Sant'Anna-style weights reweight never-treated units to each cohort's covariate distribution. Second, exposure weights standardise each exposure subgroup to its group's covariates. The treatment and exposure propensity models may use **different covariate sets**.
- **Inference.** In a conditional finite-population framework under approximate neighbourhood interference and network ψ-dependence, the authors prove asymptotic linearity and joint normality of the group-time estimators. They give a **network-HAC** covariance estimator and an HAC Gaussian **sup-t bootstrap** for pointwise and simultaneous intervals.
- **Monte Carlo.** Circular-lattice network (first- and second-order neighbours), spatial autocorrelation in outcomes and covariates ρ_Y, ρ_X ∈ {0, 0.3, 0.6}, multinomial-logit staggered timing, and exposure driven by the share of treated neighbours.

## 3. Impact — potential & realized

**Measured.**
- **Simulations:** small finite-sample bias, and empirical size of pointwise and simultaneous tests approaching nominal as n grows, under substantial cross-sectional dependence in both covariates and outcomes.
- **Application (PAYT, Emilia-Romagna, 2015–2023).** Balanced panel of 299 municipalities at exposure threshold s̄ = 0.40 (≥40% treated neighbours): 206 unexposed untreated, 35 exposed untreated, 11 unexposed treated, 47 exposed treated. Logit propensities use 2015 waste per capita and 2011 density. Bootstrap B = 9,999.
  - Pre-period (2016) estimates are near zero in all four panels.
  - **Direct effect ATT₀:** −94 kg/person in 2019, persistent between −56 and −90 through 2023. The authors' summary: 71–94 kg from 2019 on.
  - **Joint effect ATT_S:** larger, −122 kg in 2019 (91–122 kg in exposed treated clusters).
  - **ASN:** untreated municipalities bordering adopters see +18 to +36 kg/person, roughly one-fifth to one-half of the direct reduction.

**Potential.** A ready recipe for geo rollouts with spillovers: separate direct from spillover effects, avoid contaminated neighbouring controls, and report simultaneous bands that account for spatially correlated shocks. The policy reading is that conventional DiD using neighbouring towns as controls is biased, and coordinated rollouts across contiguous areas have value. Future work listed: doubly robust and ML first stages, multi-valued or continuous exposure, endogenous networks.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A solid, practitioner-shaped synthesis of staggered DiD, interference and spatial HAC

Each piece exists: Callaway–Sant'Anna IPW, exposure-group DiD, Leung's approximate neighbourhood interference, and Kojevnikov-style network dependence. The contribution is combining them for staggered adoption with population-level estimands and simultaneous bands. That is exactly the setup of a marketplace geo launch where neighbouring cities leak demand. The binary exposure threshold (s̄ = 0.40) is a modelling choice that drives the estimands. In the application the "unexposed treated" cell has only 11 municipalities, so ATT₀ leans heavily on few units. The doubly robust extension the authors defer is what most industry teams would want.

### Similar / related work

- [**Design-Based Inference for Fuzzy Difference-in-Differences**](2026-11-19-arxiv-design-based-inference-fuzzy-did.md) (in this bank). Another recent rethink of DiD inference, from a design-based angle rather than network dependence.
- [**Minimax designs and estimators for causal inference under network interference**](2026-11-17-arxiv-minimax-designs-estimators-network-interference.md) (in this bank). The experimental-design counterpart: choosing assignments when spillovers run through a network.
- [**Fold Design for Cross-Fitting on Networks and Panels**](2026-12-02-arxiv-fold-design-cross-fitting-networks-panels.md) (in this bank). Also treats correlated noise across linked units in panels, there for DML variance.

### Jargon buster

- **Neighbourhood interference** — a unit's outcome depends on treatments of nearby units, not just its own.
- **Staggered adoption** — units start treatment at different times and stay treated.
- **Double-IPW** — two layers of propensity weighting: one for who adopts when, one for who is exposed to neighbours' treatment.
- **Network-HAC** — standard errors robust to heteroskedasticity and to correlation that decays with network distance.
- **Sup-t bootstrap** — builds bands that cover all time points simultaneously at the stated level.
