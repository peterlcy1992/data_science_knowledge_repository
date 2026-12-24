---
id: booking-comparing-interference-randomization-units-pricing
title: "Measuring the Difference in Interference Level between Two Online Experiment Randomization Strategies"
source: "Booking.com ML & DS Blog — Zilko & Guarnerio"
url: "https://booking.ai/measuring-the-difference-in-interference-level-between-two-online-experiment-randomization-5edfbc355e3f"
published: "2026-12-17"
added: "2026-12-24"
category: experimentation-causal
tags: [booking-com, interference, sutva, randomization-unit, pricing-experiments, search-query-randomization, cookies, switchback, a-b-testing]
novelty: 4
sourced_via: "full-text fetch"
---

# Measuring the Difference in Interference Level between Two Online Experiment Randomization Strategies

**Source:** [Booking.com ML & DS Blog — Zilko & Guarnerio](https://booking.ai/measuring-the-difference-in-interference-level-between-two-online-experiment-randomization-5edfbc355e3f) · Published 2026-12-17 · Added 2026-12-24
**Category:** Experimentation & Causal Inference · **Tags:** `booking-com`, `interference`, `sutva`, `randomization-unit`, `pricing-experiments`, `search-query-randomization`, `cookies`, `switchback`, `a-b-testing`

## TL;DR

When shoppers clear cookies or switch devices, one person can see both arms of a pricing test. Randomizing by search query avoids that route but opens another, because one person makes many searches. Booking.com did not try to estimate either bias. It ran both designs at the same time with identical price changes and compared the measured uplifts. Under the authors' model, the design with the larger uplift has more interference. In two separate runs, cookie/device randomization showed an uplift about 2 percentage points larger, so Booking.com prefers search-query randomization for pricing tests.

## 1. Business context

- **The problem.** Pricing tests need people to stay in one arm. Cookies, devices and accounts all leak, which breaks the assumption that one unit's outcome does not depend on another's assignment.
- **The usual fix is costly.** Grouping related units into clusters reduces interference, but it lowers the effective sample size, raises variance and needs a clustering model to be built and maintained.
- **The reframed question.** If two randomization units have similar statistical power, which has less interference? That is enough to choose a design, even if neither bias is known.

## 2. Technical details

**The design**

1. Run two independent experiments together: one randomized by search query, one by cookie (web) or mobile device (app).
2. Give both the same treatment. Control prices are marked up and test prices marked down by the same amount, which keeps the cost neutral. The post's ±2% figures are illustrative.
3. Every eligible user enters both. Price changes add up, so a user in both test arms gets a double discount.
4. Compare the relative uplift in transactions between the two experiments.

**The argument (Theorem 1).** Let *C* be control transactions without interference, *TU* the true gain, and *I* the number of transactions that interference moves. The proof takes interference as removing *I* from control and adding *I* to test:

*observed uplift = (TU + 2I) ÷ (C − I)*

Both experiments share the same *C* and *TU*, so the one with the larger observed uplift has the larger *I*.

**Assumptions the authors state.** The two experiments are independent, meaning users do not behave differently because they are in both. Treatments add up. If running them together is not possible, an adapted switchback (alternating the two over time) also works, provided it corrects well for seasonality.

## 3. Impact — potential & realized

**Realized**

- Cookie/device randomization gave an uplift about **2 percentage points larger** than search-query randomization.
- The authors call this a substantial proportion of the treatment effect. It was statistically significant in both runs; the second was run as a retest to guard against false discovery.
- Conclusion at Booking.com: search-query randomization is the better design for pricing tests, with the added benefit of a consistent user experience.

**Not reported.** Sample sizes, durations, intervals, the total uplift and the real size of the price change. The results chart is anonymized.

**Limits stated by the authors.** The method gives the *difference* in interference, not its level. Interference between different users, through network effects, is a separate matter.

**Potential.** The authors say the design could extend beyond pricing.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a cheap experiment about experiments, resting on one assumption you must check

**What is new.** Comparing two designs to detect interference has precedents, for example running individual and cluster randomization side by side. The practical idea here is to compare two *cheap* units of similar power on the same users, with no clustering at all.

**The assumption doing the work.** The theorem needs interference to *exaggerate* the uplift: a shopper who sees both prices books the cheaper one, so a sale leaves control and lands in test. That is plausible for prices. In many other tests, seeing both arms *dilutes* the effect, and the larger uplift would then come from the cleaner design. The conclusion would flip. The post does not discuss this case.

**Other caveats**

- *Equal baselines.* The proof needs both experiments to have the same underlying transactions and true effect. That holds by construction only if exactly the same traffic enters both.
- *A lower bias is not a low bias.* Search-query randomization could still be materially biased.
- *Consistency has two meanings.* Per-query assignment is stable for a given search, but the same person can still see different treatments across searches.

**What to do on Monday.** Before copying this, write down how a person exposed to both arms would behave in *your* test. If they shift purchases toward test, use the rule as written. If exposure blurs the two arms, reverse it. If you cannot tell, the comparison shows that interference differs but not which design is better.

### Similar / related work

- [**Choosing Online Experiment Designs under Interference in Ads, Recommendations, and Member-Experience Systems**](2026-10-13-arxiv-experiment-design-under-interference-robust-selector.md) (in this bank) — picks among designs by worst-case planning risk; Booking.com measures two designs directly
- [**Using Marketplace Marginal Values to Address Interference Bias**](2026-09-11-lyft-marketplace-marginal-values-interference-bias.md) (in this bank) — Lyft's route: address the bias rather than compare designs
- [**Cluster-Level Experiments using Temporal Switchback Designs**](2026-10-05-arxiv-cluster-switchback-airline-pricing.md) (in this bank) — a clustered, time-alternating alternative, also for pricing

### Jargon buster

- **Interference** — When one unit's outcome is affected by another unit's assignment, or one person ends up in both arms.
- **SUTVA** — The assumption that each unit's outcome depends only on its own treatment.
- **Randomization unit** — What gets assigned to an arm: a person, device, cookie or search query.
- **Uplift** — The relative change in an outcome between test and control.
- **Cluster randomization** — Assigning whole groups of related units together so they share an arm.
- **Switchback** — Alternating treatments over time periods rather than across users.
