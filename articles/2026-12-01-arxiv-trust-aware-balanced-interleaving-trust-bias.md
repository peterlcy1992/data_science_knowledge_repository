---
id: arxiv-trust-aware-balanced-interleaving-trust-bias
title: "Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias"
source: "Huawei Ireland Research Centre / Huawei Nanjing R&D (arXiv cs.IR)"
url: "https://arxiv.org/abs/2611.41307"
published: "2026-11"
added: "2026-12-01"
category: search-ranking
tags: [interleaving, online-evaluation, trust-bias, position-bias, inverse-propensity-weighting, positivity, multileaving, ranker-selection, swiss-tournament, ab-testing]
novelty: 4
sourced_via: "full-text fetch"
---

# Trust Matters: Unbiased Interleaving for Ranker Selection Under User Trust Bias

**Source:** [Huawei Ireland Research Centre / Huawei Nanjing R&D (arXiv cs.IR)](https://arxiv.org/abs/2611.41307) · Published 2026-11 · Added 2026-12-01
**Category:** Search & Ranking · **Tags:** `interleaving`, `online-evaluation`, `trust-bias`, `position-bias`, `inverse-propensity-weighting`, `positivity`, `multileaving`, `ranker-selection`, `swiss-tournament`, `ab-testing`

## TL;DR

Interleaving compares two rankers inside one result list and needs far less traffic than an A/B test. The best-known "unbiased" variant, Amazon's debiased balanced interleaving (Bi et al., 2022), is proved unbiased only if users click viewed items at random. Simionato et al. show that under **trust bias** (users click higher-ranked items more, even at equal relevance) that method's false-positive rate grows with sample size. They propose **Trust-Aware Balanced Interleaving**, which weights each ranker's click opportunities by a position-dependent trust factor b(k). It is provably unbiased for any b(k) and reduces to Amazon's method when trust is uniform. For choosing among many rankers, they show a naive multileaving extension loses fidelity and instead propose a Swiss-tournament pairwise procedure with sub-quadratic cost that hands a top-k shortlist to an A/B/n test.

## 1. Business context

Ranking teams test many candidate rankers. A/B tests are reliable but need a lot of traffic, especially with more than two variants. Interleaving merges two rankers' lists into one, shows it to the user, and credits clicks back to the ranker that contributed the item. It has much lower variance and gives faster decisions, but it is harder to interpret and can disagree with A/B results.

Two properties matter (Chapelle et al., 2012):
- **Unbiasedness:** no winner is declared when the user has no preference.
- **Fidelity:** the better ranker is detected given enough feedback.

Balanced interleaving (BI) is biased when lists overlap. Team Draft Interleaving (TDI) fixes that but loses fidelity. Bi et al. (2022, Amazon Search) kept BI's merge, which yields only two possible interleaved lists per ranker pair and so can be **cached**, and added inverse-propensity credit weighting. The authors call it "the most principled and practically applicable approach". Its guarantee rests on the assumption that all viewed positions are equally likely to be clicked. Real users show trust bias, which grows as systems improve and put better results on top.

## 2. Technical details

**Click model.** Users view item i_k with V(i_k) and engage with E(i_k). Given a view, P(E=1 | V=1) = b(k)·rel(i_k): perceived relevance is intrinsic relevance times a rank-dependent trust factor b(k) ∈ [0,1] (following Agarwal et al., 2019).

**Trust-Aware Balanced Interleaving.**
- Uses BI's merge. Items proposed by both rankers are shown but get no credit (as in Bi et al. 2022; Zhang et al. 2025).
- Corrected credit for ranker R: C̃_R = Σ 1(A(i_k)=R)·V(i_k)·E(i_k) / d̂_R.
- d̂_R = Σ 1(A(i_k)=R)·V(i_k)·b(k) / Σ 1(A(i_k)≠∅)·V(i_k)·b(k). This is R's share of the *trust-weighted* viewed, creditable slots.

**Results.**
- **Theorem 1 (unbiasedness):** for a "uniform-relevance" user (rel(i) = α for all items, clicks still subject to trust bias), the expected credit difference between the two rankers is zero, for any b.
- **Reduction (§4.2):** with b(k) = β constant, d̂_R becomes the plain exposure share used by Bi et al. (2022). Their method is the no-trust-bias special case.
- **Failure mode (§4.3):** when lists differ in length of unique contributions (Figure 1: R₁ contributes 5 items, R₂ 2), some slots are attributed to one ranker under every ordering, which violates **positivity**. Bi et al.'s global normalisation then treats low slots as being as valuable as high ones. Under trust bias it gives R₂ higher expected credit with no real preference. The paper calls this a "previously unrecognized failure" of propensity-scored interleaving.
- b(k) need not be monotone, so grid or card layouts are covered.

**Many rankers.**
- **Multileaving counterexample (§5.1):** extend the credit rule to three rankers and let a user click i₁ and i₂. The best ranker R₁ ranks both on top, but a click on i₂ credits only R₂, so the interleaver returns a tie between R₁ and R₂. Fidelity is lost.
- **Interleaving vs. A/B can disagree** even for positively correlated metrics (worked example in Appendix B), because interleaving moves items to different positions.
- **Iterative Candidate Selection:** a Swiss-tournament style procedure. Each round pairs rankers of similar standing and runs pairwise interleaving. Wins, ties and losses are tracked, and rankers that cannot reach the top-k or that perform statistically worse than random are pruned. It runs at most T ≪ N rounds with at most N/2 comparisons each, so the cost is O(NT). **Theorem (Appendix D):** pruning removes a true top-k ranker with probability at most α. It assumes a positive correlation between A/B metrics and interleaving credit, and needs no transitivity of pairwise preferences, unlike the all-pairs aggregation of Bi et al. (2023).

**Estimating b.** In practice b̂(k) = N_k^click / N_k^exp, the clicks observed at rank k divided by those expected from relevance alone, from a preliminary collection experiment.

## 3. Impact — potential & realized

All experiments are **semi-synthetic**: relevance comes from MSLR-WEB30K features, clicks are simulated with b(k) = β^k and an nDCG-style view decay. The authors note that no public click dataset has ground truth for comparing interleaving methods.

**Measured.**
- **Type-I error (uniform-relevance users, β from 0.5 to 1, 100 repetitions, 10 sessions per user):** the Bi et al. (2022) method's false-positive rate rises as the sample grows whenever β < 1, and the effect disappears at β = 1. Trust-Aware BI (with estimated b̂), the team-draft variant of Zhang et al. (2025) and a clicks-per-session A/B test all stay around the nominal 5%.
- **Power (informed users):** Trust-Aware BI and Bi et al. have "substantially higher power" than the TDI variant and A/B. Power falls as trust bias strengthens. Bi et al.'s power stays "artificially high" because many of its detections are false positives.
- **Robustness (Appendix E):** results are consistent for Yahoo! LTR and iStella relevance, for five trust-bias shapes (exponential, linear, nDCG-style, logarithmic, and a reverse-U peaking mid-list), and for list lengths 10–30. An estimated b̂ from as few as 100 collection sessions already gives "a substantial reduction in bias" relative to Bi et al. The false-positive rate stays controlled when the number of collection sessions is of the same order as the number of interleaving users.
- **Query-level disagreement with A/B (β = 1, 100,000 runs):** 11.64% for Trust-Aware BI, 11.93% for Bi et al., 30.59% for TDI and 25.87% for the Zhang et al. TDI variant.
- **Candidate selection (200 rankers, β = 0.9, α = 0.05, 75 users × 10 sessions, 100 runs):** starting from T = 8 rounds (the minimum to isolate the best under infinite power), the procedure "reliably retains" R₁ as T grows, and recovery of the true top-k improves with T.

**Potential.** Keeps BI's two-list caching, so production latency is unaffected. Gives a principled interleaving-to-A/B/n funnel for teams with large ranker pools. Code is released in an anonymised repository. No production deployment numbers are reported.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A clean diagnosis of a hidden false-positive engine in the "unbiased" interleaving that industry copied

The fix is a one-line change to the propensity denominator. The value is the diagnosis: a positivity violation plus position-dependent trust makes the Amazon estimator's false-positive rate *grow with traffic*, which is the worst possible failure for an online test, since more data makes you more confident in a wrong answer. Anyone running debiased BI should check whether their unique-contribution slots are lopsided.

Caveats: everything is simulated, and the trust model is multiplicative and known up to estimation. The method moves the problem to estimating b(k) well, and the paper's own Figure 5 shows a poor b̂ brings bias back. In real systems b(k) differs by query class and device, and estimating it from "expected clicks based solely on relevance" needs relevance labels you may not have. A randomisation-based b(k) estimate (result swapping, as in the unbiased-LTR literature) would be the natural production companion. The Swiss-tournament selector is pragmatic, and its α guarantee depends on the stated positive-correlation assumption between interleaving credit and A/B metrics, which the 11–12% query-level disagreement rate shows is not trivial.

### Similar / related work

- [**How Expedia Ranks Lodging: Objective Functions, Signals, and a Three-Stage Experimentation Funnel**](2026-09-22-expedia-lodging-ranking-objective-functions.md) (in this bank). A production funnel with interleaving ahead of A/B. This paper's selector formalises that stage for many rankers.
- [**Improving Uber Eats Home Feed Recommendations via Debiased Relevance Predictions**](2026-09-24-uber-debiased-position-bias-eats-feed.md) (in this bank). Position-bias correction for *training* a ranker; this paper corrects the *comparison* of rankers.
- **Debiased balanced interleaving at Amazon Search** (Bi et al., CIKM 2022). The baseline that this framework generalises and shows to be biased under trust bias.
- **Addressing trust bias for unbiased learning-to-rank** (Agarwal et al., WWW 2019). Source of the trust-bias click model; related affine corrections (Vardasbi et al., 2020) target relevance estimation, not ranker comparison.

### Jargon buster

- **Interleaving** — merging two rankers' results into one list and crediting each click to the ranker that contributed the item.
- **Trust bias** — users click higher-ranked items more because they trust the ordering, even when the items are equally relevant; distinct from position bias, which is about not *seeing* low items.
- **Positivity** — every slot must have a non-zero chance of being credited to either ranker; otherwise weighting cannot correct for unequal exposure.
- **Fidelity** — with unlimited feedback, the method detects the truly better ranker.
- **Multileaving** — interleaving more than two rankers at once.
- **Swiss tournament** — each round pairs competitors with similar records, so the top emerges in far fewer games than all-play-all.
