---
id: arxiv-designing-interleaving-experiments-online-platforms
title: "Designing Interleaving Experiments for Online Platforms"
source: "arXiv (stat.ME) — Cheng, Chen, Gao & Si (HKUST, University of Toronto, CUHK Shenzhen)"
url: "https://arxiv.org/abs/2612.49622"
published: "2026-12"
added: "2027-01-01"
category: experimentation-causal
tags: [interleaving, ab-testing, experimental-design, recommender-evaluation, choice-models, statistical-power, heterogeneous-users, expedia]
novelty: 4
sourced_via: "full-text fetch"
---

# Designing Interleaving Experiments for Online Platforms

**Source:** [arXiv (stat.ME) — Cheng, Chen, Gao & Si (HKUST, University of Toronto, CUHK Shenzhen)](https://arxiv.org/abs/2612.49622) · Published 2026-12 · Added 2027-01-01
**Category:** Experimentation & Causal Inference · **Tags:** `interleaving`, `ab-testing`, `experimental-design`, `recommender-evaluation`, `choice-models`, `statistical-power`, `heterogeneous-users`, `expedia`

## TL;DR

Interleaving mixes the items of two recommenders into one list and watches which ones users pick. It needs far less traffic than an A/B test, but it can point to the wrong winner. This paper works out, under two standard models of choice, which mix is safe. For clicks or bookings, show only the items on which the two recommenders differ. For revenue or profit, show every item from both. In simulations built on Expedia hotel searches, an A/B test with 40,000 searches detected a real booking gain 20% of the time. The recommended interleaving test detected it 99% of the time.

## 1. Business context

- **The problem.** Users click or buy only a small fraction of what they are shown. An A/B test that compares two recommendation algorithms can therefore need a lot of traffic to detect a real improvement.
- **The shortcut.** Interleaving shows every user items from both algorithms in one list. Each user compares them directly, which removes much of the noise from differences between users.
- **The catch.** A mixed list changes what competes with what, and whether people pick anything at all. The result can be biased, or can even have the opposite sign to the A/B test. The authors cite production studies that report imperfect agreement between the two methods.
- **The question.** When does interleaving point in the same direction as the A/B test, and which version has the most power?

## 2. Technical details

**Two ways to mix.** Suppose the new algorithm recommends A, B, S and the old one C, D, S.

| Design | What every user sees | Recommended for |
|---|---|---|
| Symmetric difference | A, B, C, D (shared item left out) | Demand: clicks, orders, bookings |
| Union | A, B, C, D, S | Rewards that differ by item: price, margin, ad revenue |

**Two models of choice**

- *Independent demand:* each item is picked or not, regardless of the others.
- *Multinomial logit:* the user picks at most one item, and all items compete with each other and with leaving.

**What "valid" means.** The expected result must have the same sign as the A/B effect for every possible setting of the choice model. Only then are designs compared on power.

**Demand.** Score +1 when a user picks an item only the new algorithm recommended, −1 for an item only the old one recommended, and average. With the symmetric-difference design, no other valid procedure has higher power in large samples under these models. It needs at most half the users of a 50/50 A/B test.

**Rewards.** Under multinomial logit, the symmetric difference can fail because the hidden shared items matter. In the paper's example, two markets produce identical data under this design, yet the true effect is positive in one (+1/6) and negative in the other (−1/28). No analysis can fix that. The union design is the only fixed mix that works for every set of rewards. Its estimator takes the average reward from the new algorithm's items among users who did not pick an old-only item, and subtracts the mirror image.

**Different kinds of users.** Simple pooling can backfire. In another example, 90% of users buy almost whatever they are shown. They add 93% of the noise and 0.1% of the effect, and plain interleaving becomes weaker than an A/B test. The fix is to weight each user group by its signal relative to its noise. The authors give a test that estimates these weights from the same data and still controls false alarms in large samples.

**The test bed.** Two booking models were fitted to 83,978 Expedia searches with randomly ordered hotels. The richer model, which uses booking history, then served as the "truth" for simulated choices. The new algorithm ranks with the richer model and the old one with the simpler model. Each list has 5 to 10 hotels, and the two differ in about one on average.

## 3. Impact — potential & realized

**Realized, in simulation: how often a real improvement was detected** (one-sided 5% tests, 500 runs)

| Outcome and method | 2,500 searches | 20,000 | 40,000 |
|---|---|---|---|
| Bookings: A/B test | 6% | 13% | 20% |
| Bookings: interleaving, unweighted | 15% | 64% | 94% |
| Bookings: interleaving, estimated weights | 20% | 82% | 99% |
| Price reward: A/B test | 7% | 9% | 12% |
| Price reward: interleaving, unweighted | 13% | 48% | 71% |
| Price reward: interleaving, estimated weights | 21% | 59% | 83% |

- **The baseline was a strong one.** The A/B test was adjusted for booking history and used the best possible traffic split.
- **Traffic.** With estimated weights, interleaving on 2,500 searches matched or beat the A/B test on 40,000.
- **False alarms** stayed near 5% in all plotted methods and sample sizes.
- **Why weights helped.** Searches with booking history were 4% of traffic, but the booking effect there was about 29 times as large (0.0233 against 0.0008).

**Potential.** A platform could screen more algorithm changes on the same traffic and keep A/B tests for the finalists. The paper does not test this workflow.

**Limits**

- No live experiment was run. User choices were simulated.
- The guarantees hold under the two choice models. The paper shows that the symmetric-difference test can give a false positive under a broader class of preferences.
- The test with user groups assumes that the new algorithm helps all groups or hurts all groups.
- The theory treats each list as a set of equal length. Position on the page is not modelled.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — it turns "interleaving usually agrees" into conditions you can check

**Why it scores a 4.** Interleaving has been used for two decades, mostly justified by how often it agreed with past A/B tests. This paper asks when agreement is guaranteed, and gives a different answer for clicks than for money. That split is the useful part. Many teams read revenue off an interleaved list as if it were clicks.

**Where I would be careful**

- *The simulation is friendly to the method.* The simulated users follow the same type of model that the theory assumes. Real users may not.
- *Position matters in practice.* Real interleaving has to decide who goes first. That is a large source of bias, and it is outside this paper.
- *You get a direction, not a size.* For demand, the score does not tell you how many extra bookings to expect. You still need an A/B test for the business case.
- *Hiding shared items changes the product.* The symmetric-difference design removes the items both algorithms agree on, which are often the best ones. Few product owners will accept that. The union design is easier to ship, and for demand it keeps the guarantee of at least twice the efficiency.
- *Mixed effects break the guarantee.* If a change helps new users and hurts loyal ones, the weighted test can name the wrong winner.

**What to do on Monday.** If you already interleave, check which metric you read from it. If it is revenue or margin, confirm that shared items are shown, and recompute the result using the "did not pick a rival-only item" filter. Then compare the sign with your last five A/B tests.

### Similar / related work

- [**Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias**](2026-12-01-arxiv-trust-aware-balanced-interleaving-trust-bias.md) (in this bank) — covers the position side that this paper leaves out
- [**Power-Optimal Covariate Adjustment for Switchback Experiments**](2026-11-09-doordash-power-optimal-cupac-switchback-experiments.md) (in this bank) — a different route to more power from the same traffic
- [**Measuring the Difference in Interference Level between Two Online Experiment Randomization Strategies**](2026-12-24-booking-comparing-interference-randomization-units-pricing.md) (in this bank) — another case where the design can bias the answer

### Jargon buster

- **Interleaving** — Showing each user one list that mixes items from two algorithms, then crediting each pick to the algorithm that supplied it.
- **Assortment** — The set of items shown to a user.
- **Multinomial logit** — A choice model in which each item has a weight, and the chance of picking it is its weight divided by the total, including "buy nothing".
- **Statistical power** — The chance that a test detects an effect that is really there.
- **Semi-synthetic** — Real inputs (here, Expedia searches and hotels) with simulated outcomes, so the true answer is known.
