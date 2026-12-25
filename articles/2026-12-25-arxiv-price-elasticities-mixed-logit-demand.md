---
id: arxiv-price-elasticities-mixed-logit-demand
title: "Price Elasticities in Mixed Logit Demand Models"
source: "arXiv (econ.EM) — Goldszmidt, Henry de Frahan, List, Mogstad, Muir & Torgovitsky"
url: "https://arxiv.org/abs/2612.38142"
published: "2026-12"
added: "2026-12-25"
category: statistical-modeling
tags: [price-elasticity, demand-estimation, mixed-logit, blp, random-coefficients, field-experiment, instrumental-variables, specification-test, pricing, markups]
novelty: 4
sourced_via: "full-text fetch"
---

# Price Elasticities in Mixed Logit Demand Models

**Source:** [arXiv (econ.EM) — Goldszmidt, Henry de Frahan, List, Mogstad, Muir & Torgovitsky](https://arxiv.org/abs/2612.38142) · Published 2026-12 · Added 2026-12-25
**Category:** Statistical Modeling · **Tags:** `price-elasticity`, `demand-estimation`, `mixed-logit`, `blp`, `random-coefficients`, `field-experiment`, `instrumental-variables`, `specification-test`, `pricing`, `markups`

## TL;DR

Mixed logit is the standard tool for turning sales data into price elasticities, markups and merger forecasts. This paper shows that in its common forms, a product's own-price elasticity is close to a quadratic function of its price. Two products at the same price get nearly the same elasticity, whatever else differs. The shape comes largely from the model, not the data. The authors then check against a randomized price test on toothpaste in 4,512 US stores. The model's estimates barely line up with the experimental ones, and even the most flexible version they could estimate is statistically rejected.

## 1. Business context

- **The decision.** Own-price elasticity feeds price setting, margin estimates and merger analysis. If the model fixes the elasticity, it largely fixes those answers too.
- **What people believed.** Plain logit is known to give elasticities that are roughly proportional to price. Mixed logit, which lets tastes vary across shoppers, is often described as the cure.
- **What the paper argues.** The cure works for *cross*-price elasticities (how rivals' sales respond). It often does not work for *own*-price elasticities.
- **How common the problem is.** The authors classified 25 papers from five top economics journals, 2018–2026. Of the 20 using random coefficients in their main results, 12 allow no correlation between price taste and other tastes, 7 get it only as a by-product of demographics, and 1 estimates it freely.

## 2. Technical details

**The model.** Each shopper type has its own price sensitivity and its own taste for features such as brand or flavour. A product's market share averages the choice probabilities over types.

**Why the elasticity collapses to a function of price**

1. *Small choice probabilities.* With many products, each type buys any one product rarely. The elasticity then depends only on price and on features whose taste varies by shopper.
2. *Independent tastes.* If price sensitivity is unrelated to other tastes, the other features nearly drop out too. Price is what remains.
3. *Smoothness.* The logit structure makes the remaining curve very smooth, so a quadratic fits well. In the simplest case (normally distributed price sensitivity, a near-constant chance of buying nothing):

*own-price elasticity ≈ (average sensitivity × price) + (variance of sensitivity × price²)*

**What breaks the pattern.** Correlation between price sensitivity and other tastes, or products with large shares. Correlation lets products with different features sit on different curves, but each curve is still close to quadratic.

**The test**

- **Data.** A large national US retailer randomized prices for nine weeks in late 2022, across 4,512 stores in 2,236 clusters. The toothpaste test covered 157 products in 58 price lines, most with a low, middle and high price.
- **Benchmark.** A separate instrumental-variable regression per product, using the randomized price. It needs no logit assumption and has a clear meaning: a weighted average of price responses.
- **Comparison.** Compute the same weighted average from each fitted logit model. A correctly specified model should match, which the authors confirm by simulation.

## 3. Impact — potential & realized

**Realized: the shape is nearly built in**

- Across eight applications (cars in three countries, liquor, Medicare plans, painkillers, cereal), dropping the choice-probability term changes elasticities by a median of under 3%.
- A quadratic in price explains a median 92% or more of the variation across products in six of the eight. The exceptions are painkillers (83%) and the synthetic cereal data (68%).
- In the cereal data, a price-only formula misses by a median 4.1% with independent tastes and 20.7% with correlated tastes.

**Realized: against the experiment**

| Toothpaste model | Products where the model is rejected (5% level) | Same, most conservative test |
|---|---|---|
| Standard logit | 67.5% | 64.3% |
| Random price taste only | 43.3% | 40.1% |
| Independent random tastes | 42.7% | 35.7% |
| Independent, plus income | 42.0% | 34.4% |
| Correlated with price taste | 33.1% | 24.2% |

- A joint test rejects all five models (p < 0.001).
- With independent tastes, model and experiment are essentially uncorrelated across products (R² near zero). Correlation helps somewhat, but R² stays low.
- Restricting to products whose stores closely followed the assigned prices does not rescue the models.

**Realized: downstream.** In the cereal data, markups mostly inherit whichever shape the analyst chose for price. Merger effects do too when the acquiring product is typical, less so when it is unusual.

**Potential.** The diagnostics run on any fitted mixed logit. The authors recommend plotting own-price elasticity against price, reporting how well price alone predicts it, and allowing correlated tastes, either directly or through shared demographics.

**Limits stated by the authors.** The results concern common specifications, not everything mixed logit could do in theory. They apply least when there are few products or large shares. The model could not be estimated with fully free correlations, or with correlations and income effects together. The experiment covers one category.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a familiar suspicion turned into a mechanism, a cheap diagnostic and a hard experimental test

**What is new.** Earlier papers noticed the pattern and worried about it. This one explains why it happens, measures it in published applications, and tests it against randomized prices. The last step is rare: most demand models never meet an experiment.

**The part to remember.** Adding random coefficients *feels* like adding flexibility. Here it changed the level of the elasticities a lot and their pattern across products very little. A richer model is not the same as a model that listens to the data on the question you care about.

**Where I would be careful**

- *Rejected is not the same as useless.* With thousands of stores, small gaps become significant. The near-zero R² is the more damaging finding, and part of any low R² is noise in the experimental estimates. The paper's simulations suggest a correct model would still score high.
- *The test does not name the culprit.* It could be the logit shock, the bell-shaped tastes, or the choice of five yes/no features. The fix is not obvious from the rejection.
- *One category, one retailer.* Toothpaste has many similar products with small shares, which is exactly where the approximation bites hardest.
- *Affiliation.* One author is at Walmart. The paper does not name the retailer.

**What to do on Monday.** Take your current elasticity model and plot elasticity against price, one dot per product. If the dots trace a clean curve, ask what the data contributed. Then find products with similar prices but different roles (a private label and a leading brand, say) and randomize prices on those first. That is where the model has the least to say.

### Similar / related work

- [**The Science of Price Experiments in the Amazon Store**](2026-09-08-amazon-price-experimentation.md) (in this bank) — how to run the randomized price tests that this paper uses as its benchmark
- [**Measuring the Difference in Interference Level between Two Online Experiment Randomization Strategies**](2026-12-24-booking-comparing-interference-randomization-units-pricing.md) (in this bank) — choosing the unit to randomize in a pricing test
- **Berry, Levinsohn & Pakes (1995), "Automobile Prices in Market Equilibrium"** — the paper that made mixed logit the standard, and one of the eight applications re-examined here

### Jargon buster

- **Own-price elasticity** — The percentage change in a product's sales when its own price rises by 1%.
- **Cross-price elasticity** — The percentage change in one product's sales when another product's price rises by 1%.
- **Logit demand model** — A model where shoppers pick the option with the highest score, made of product features plus random noise.
- **Mixed logit (random coefficients, "BLP")** — A logit where tastes, such as price sensitivity, differ from shopper to shopper.
- **Instrumental variable** — Something that shifts the price but affects sales only through the price. Here it is the randomly assigned price.
- **Markup** — Price minus the cost of producing one more unit.
- **Specification test** — A check of whether a model's assumptions fit the data, rather than whether an effect exists.
