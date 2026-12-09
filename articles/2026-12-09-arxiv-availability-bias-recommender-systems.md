---
id: arxiv-availability-bias-recommender-systems
title: "When the Best Items Disappear First: Availability Bias in Recommender Systems"
source: "arXiv (cs.IR)"
url: "https://arxiv.org/abs/2612.13427"
published: "2026-12"
added: "2026-12-09"
category: statistical-modeling
tags: [availability-bias, negative-sampling, discrete-choice, conditional-logit, partial-likelihood, offline-evaluation, model-selection, endogenous-availability, marketplaces, donorschoose]
novelty: 4
sourced_via: "full-text fetch"
---

# When the Best Items Disappear First: Availability Bias in Recommender Systems

**Source:** [arXiv (cs.IR)](https://arxiv.org/abs/2612.13427) · Published 2026-12 · Added 2026-12-09
**Category:** Statistical Modeling · **Tags:** `availability-bias`, `negative-sampling`, `discrete-choice`, `conditional-logit`, `partial-likelihood`, `offline-evaluation`, `model-selection`, `endogenous-availability`, `marketplaces`, `donorschoose`

## TL;DR

On "demand-depleted" marketplaces (crowdfunding, jobs, rentals, secondhand goods) the most attractive items close first. Standard negative sampling then counts closed items as if later users rejected them. Zhou, Li & Wu (UT Knoxville / Georgia Tech) prove that the naive whole-catalog estimator converges to true utility *plus an item-specific availability shift*. They propose the **active-set estimator**: score each choice only against items open at that moment, and prove it is consistent. On the full DonorsChoose log, whole-catalog evaluation would have led the platform to drop funding-progress features and deploy a model that is 14% less accurate and captures 9% fewer donation dollars.

## 1. Business context

- **The setting.** Recommenders learn by contrasting a chosen item with sampled "negatives", and offline evaluation ranks a held-out choice among sampled candidates. Both steps usually assume every catalog item was available. That holds for a streaming catalog. It fails where items leave the market once demand consumes them, such as a filled job, a rented flat or a fully funded project.
- **Why it bites.** Availability is then an outcome of the same demand the model is trying to predict, which the authors call *endogenous availability*. In their job-board example, a popular posting filled on Wednesday is used as a negative for a Thursday visitor. The model learns to underrate it and similar new postings, and evaluation marks a model "wrong" for ranking it highly.
- **Scale cited.** Airbnb bookings of $91B in 2025, and $1.7B funded on DonorsChoose since 2000. Prior samplers (static, hard-negative, exposure-aware) all work *within* a candidate set taken as given. The bias here enters through *which items are eligible* for that set.
- **The practical question:** how should a team train, evaluate and select a recommender when demand decides the choice set?

## 2. Technical details

- **Model.** Each interaction is a conditional-logit choice from the active set A_n (items posted by t_n and not yet closed). The estimator maximises Σ[v_c − log Σ_{k∈C_n} e^{v_k}] over a candidate set C_n. The *naive estimator* uses C_n = whole catalog S. The *active-set estimator* uses C_n = A_n.
- **Proposition 1 (rejection-unavailability confound).** The naive estimator gives v̂_j − v̂_k → (v⁰_j − v⁰_k) + (b_j − b_k). Here b_j = log(f_j / m_j), where f_j is *exposure* (the long-run share of observations in which j is open) and m_j is *competition mass* (the harmonic mean of the logit denominator while j is open). More data does not remove the shift. A pair is inverted iff the true gap is smaller than the shift gap. When availability is independent of choices, these two parts reduce to the censoring and forced-substitution sources of stockout bias.
- **Direction via ρ = Cov(v⁰, b).** Demand-depleted platforms (capacity rule) have ρ < 0, so estimates are compressed and rankings can invert. Demand-sustained platforms (e.g. auctions where each bid extends the countdown) have ρ > 0, so gaps widen and rankings are largely kept. Schedule-only closure gives ρ ≈ 0. The authors argue that the declared closure rules reveal the sign *before* any model is trained. Feature-based models carry the shift onto features shared by closed items, so the bias also reaches items that never closed (e.g. funding progress gets too little or even negative weight).
- **Proposition 2 (consistency).** If items are linked by chains of co-availability (a connected co-availability graph), the active-set estimator is consistent "regardless of how closure depends on past choices". The proof uses Cox partial likelihood and counting-process theory (Cox 1975, Andersen & Gill 1982): the active set is fixed by prior history, much as a risk set is. The result extends to uniform sampled negatives from A_n and to well-specified linear (and regular nonlinear) covariate utilities.
- **Proposition 3 (evaluation distortion).** E[r_naive] − E[r_active] = M·κ_n·(P^C − P^A), where κ_n is the closed share of the catalog and P^C and P^A are the fractions of closed and open items the model ranks above the chosen one. The size of this distortion is model-specific, so it can reverse model order (Prop. II.3).
- **Algorithm (4 steps).** (1) Reconstruct A_n from *lifecycle records* (posting time, plus schedule, capacity and lapse closure rules). (2) Train with negatives sampled uniformly from A_n using the sampled conditional logit (InfoNCE form; BPR and full softmax are special cases). (3) Evaluate on groups drawn from A_n. (4) Select models, early-stop and tune on those groups. Only the candidates change, so it is model-agnostic.
- **Simulation.** 30 items, 150 choosers × 500 episodes, five seeds. Under success-selected closure the naive slope is .52 and a median of 84 of 435 pairs are inverted (the limit itself inverts 71). Utility-blind closure gives slope .99. Failure-selected closure gives slope 1.93. The active-set estimator recovers the truth in all three regimes, including with 1 or 5 negatives.
- **Data.** DonorsChoose 2018 release: 3.96M first donations, 2.00M donors, 1.11M projects, Jan 2013–Apr 2018, with 94.6% of the catalog unavailable at a choice. Mercari (MerRec) subsample: 347,626 purchases, 227,590 buyers, 6.79M listings, Jul–Aug 2023, 15.0% unavailable. Swoopo pay-to-bid auctions: 247,005 first bids, 59,995 bidders, 7,353 auctions, Oct–Dec 2009, 99.4% unavailable.
- **Design.** A 2×2 grid crosses training negatives (active set vs whole catalog) with evaluation candidates (active vs whole). Methods: Random, Popularity, LightGBM, FinalMLP, PinSage, LiveRec. Each has a 16-config search, five seeds, NDCG@10 over 99 negatives (NDCG@5 with 9 on Swoopo), and resampled intervals. Models are run with and without *state features* (DonorsChoose: funding share, time since posting, time to deadline; Swoopo: count of earlier bidders).

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Whole-catalog evaluation, no state features.** On DonorsChoose, scores fall: Popularity −59%, learned methods −1% to −6%. On Mercari, learned methods fall about 1%. On Swoopo, LightGBM, FinalMLP and LiveRec *rise* +11% to +17%, the reversal the theory predicts. Popularity and PinSage, which see bidder counts, fall 53% and 21%.
- **Mechanism tests.** On DonorsChoose, funded-only negatives lower the learned methods and expired-only negatives raise them. Mercari sold-only negatives lower them 22% to 29%. The one miss is Mercari lapsed listings (−2% to −3% where a small rise was predicted). The prevalence × strength prediction matches the sign of the observed rank change in all 15 method-platform cases, and the size within about a quarter in 12 of 15.
- **State features.** Correct-protocol NDCG rises (LightGBM .689→.799 on DonorsChoose and .539→.828 on Swoopo), but the distortions grow too. Whole-catalog evaluation lowers DonorsChoose scores by 38% to 89%. The 89% (FinalMLP) comes mostly from not-yet-posted projects; without them the drop is up to 29%. Whole-catalog training costs 52% to 59% on Swoopo. Running both stages on the whole catalog *hides* the training loss: DonorsChoose reports .942 for a model whose actual NDCG is .760.
- **Deployment loss.** On DonorsChoose, whole-catalog evaluation drops the state features and selects LiveRec, 14% less accurate, with 84% vs 91% donation-dollar capture. Keeping LightGBM instead gives the same 14% loss and 83% vs 91%, i.e. 9% fewer dollars. On Swoopo the losses are 32% (Eval.), 11% (Train., which deploys Popularity) and 35% (Both). Mercari selects LiveRec in every cell.

**Potential.** A cheap audit of any marketplace recommender: check the closure rules and closed-catalog share, then restrict candidates to the active set. The authors say this is also safe under exogenous closure. Prescriptions: log the item lifecycle (posting, closing, closing rule) and, where feasible, impressions. Retrieval models and offline evaluation need this even on impression-logging platforms. Adopt the active set *before* adding state features. When comparing vendors, ask whether metrics were computed over items available at each interaction. The authors note the results are observational, the high-closed-share case is measured on one platform (DonorsChoose), and the guarantees assume a conditional logit over the active set.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A clean, practical identification result that should change how marketplace recommenders are evaluated

Restricting candidates to available items is not new on its own. LiveRec does it, and stockout econometrics has corrected choice sets for decades. What is new is the full package: a closed-form limit for the naive estimator, a consistency proof that tolerates *endogenous* closure through the Cox partial-likelihood analogy, and an evaluation-distortion formula that predicts both the sign and the size of the distortion. The paper also ties all of this to a concrete deployment loss on real data. The most useful lesson for data scientists is that whole-catalog evaluation and the decision to add a feature interact: the evaluation bias makes a genuinely better feature set look harmful, and running both stages on the whole catalog hides the problem. Marketplace teams (jobs, rentals, C2C, ticketing) should copy the lifecycle-record reconstruction right away. Limits: one strongly demand-depleted dataset, Swoopo is a niche demand-sustained case, and the logit-over-active-set assumption rules out common shocks.

### Similar / related work

- [**Demand Estimation with Unobserved Stockout Substitution: Exact Likelihood Maximization**](2026-10-27-arxiv-demand-estimation-stockout-substitution-exact-mle.md) (in this bank) — the retail-econometrics version of the problem: an MNL likelihood when stockout times, and so choice sets, are unobserved. This paper instead reconstructs choice sets from lifecycle records and targets recommender training and evaluation.
- [**Learning the Platform, Not the Learner: Sequencing Shortcuts in the Offline Evaluation of Educational Recommender Systems and LLM Rankers**](2026-11-26-arxiv-learning-platform-not-learner-educational-recsys-offline-eval.md) (in this bank) — another case where the structure of the offline-evaluation protocol, not model quality, drives reported recommender accuracy.
- **Musalem et al. (2010), "Structural estimation of the effect of out-of-stocks"** (Management Science) — Bayesian structural demand estimation that quantified the bias from ignoring stockouts by simulation. This paper derives it in closed form.

### Jargon buster

- **Negative sampling** — Training or evaluating a recommender by contrasting the item a user chose with a sample of items they did not choose, which are treated as implicit rejections.
- **Active set** — The items actually open (posted and not yet closed) at the moment of a given interaction, reconstructed here from posting and closing records.
- **Availability shift** — The item-specific offset, log(exposure / competition mass), that the naive estimator adds to an item's true utility. It is low for items that close fast because they are popular.
- **Partial likelihood** — Cox's survival-analysis device of scoring each event only against the subjects still "at risk". Here each choice is scored only against items still open, which keeps the likelihood valid even when closures depend on past demand.
- **State features** — Features that reveal an item's current state (e.g. share of a funding goal raised, bidder count). They are highly predictive, but closed items show their final values, which makes these features the most exposed to availability bias.
