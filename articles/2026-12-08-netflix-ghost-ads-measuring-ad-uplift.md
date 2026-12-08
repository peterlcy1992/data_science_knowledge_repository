---
id: netflix-ghost-ads-measuring-ad-uplift
title: "To Catch an Uplift: Measuring the Impact of Ads on Netflix"
source: "Netflix TechBlog"
url: "https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d"
published: "2026-12"
added: "2026-12-08"
category: experimentation-causal
tags: [ghost-ads, ad-incrementality, brand-lift, conversion-lift, live-auction, srm, nonresponse-bias, inverse-propensity-weighting, survey-weighting, randomization, netflix]
novelty: 4
sourced_via: "full-text fetch"
---

# To Catch an Uplift: Measuring the Impact of Ads on Netflix

**Source:** [Netflix TechBlog](https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d) · Published 2026-12 · Added 2026-12-08
**Category:** Experimentation & Causal Inference · **Tags:** `ghost-ads`, `ad-incrementality`, `brand-lift`, `conversion-lift`, `live-auction`, `srm`, `nonresponse-bias`, `inverse-propensity-weighting`, `survey-weighting`, `randomization`, `netflix`

## TL;DR

Netflix measures the incremental effect of ad *exposure*, not ad *eligibility*, with ghost ads run inside the live auction. Control members go through the real auction, and if the focal ad would have won, it is withheld, the runner-up is served, and a "ghost impression" is logged. That logged impression marks which control members would have been exposed. On top of this, Brand Lift reweights survey respondents with an inverse-propensity composite weight to correct non-response bias, and Conversion Lift joins advertiser conversion events. Netflix reports that since launch in Q4 2025, the large majority of lift experiments have passed all three quality-monitoring metrics.

## 1. Business context

- **The ask.** The Netflix Ads tier reaches "over 250 million monthly active viewers worldwide as of mid-2026". Advertisers want the *incremental* impact on brand awareness, purchase intent, engagement and conversion, not just reach.
- **Why existing methods fall short.** The post calls state-of-the-art non-experimental methods "unreliable" and geo-based methods "slow to measure". Advertisers want quick, precise, fine-grained reads.
- **Eligibility vs exposure.** A plain randomised holdout measures the effect of *eligibility*, because many treated members never win an ad slot. The post's example: if 20% of treated members see the ad, the eligibility effect is 5x too small relative to the exposure effect. Advertisers pay per exposure.
- **The naive fix is biased.** Comparing exposed-treated members with *all* controls breaks randomisation. Targeting means exposed members differ from the average control (the hat-ad example).

## 2. Technical details

- **Three flavours of ghost ads:**
  - *placebo ads*: show controls an unrelated ad such as a charity PSA. This is not the true counterfactual and can itself shift behaviour.
  - *simulated-auction ghost ads*: drop the focal ad from controls' auctions and run a separate simulated auction. The result is only as good as the simulator, which can drift.
  - *live-auction ghost ads*, which Netflix uses: controls go through the real targeting, ranking and bid evaluation. If the focal ad wins, it is withheld, the runner-up is served, and a ghost impression is logged. This needs more engineering and careful monitoring because it touches live delivery.
- **Randomization.** Assignment happens on arrival, not precomputed. An allocation service hashes campaign id + member id with MurmurHash3. Assignments stay consistent per campaign–member pair, and no member is systematically in treatment or control across campaigns.
- **Enforcement.** A single intervention point after bid evaluation and before serving: a per-campaign targeting rule flags control members, and the focal ad is removed in favour of the next-best bid.
- **Logging.** Ghost impressions are logged at the moment a real impression would be logged, so control "would-have-been-exposed" counts accumulate in parallel with treatment impressions.
- **Quality monitoring.** Three cumulative per-experiment metrics, including sample-ratio-mismatch (SRM) components, should converge to about 0% as the experiment ramps, and alerts fire if any leaves a tight range. The post's embedded metric table was not in the fetched text, so the exact definitions are not reproduced here. An ecosystem-level **rolling podding SRM (rpSRM)** over a lookback window of a few hours is tracked as a median across active experiments, to catch upstream auction changes.
- **Brand Lift (rolled out 2025).** An in-product survey covers ad recall, awareness, consideration/intent and favourability. To correct **non-response bias**, respondents in each arm are reweighted to represent all ad-exposed treatment members, using an inverse-propensity composite weight w(x) built from indicators for exposure (T), being sent the survey (S), responding (R) and ad eligibility (A), given covariates X.
- **Conversion Lift.** Downstream actions such as subscribing, app downloads and in-app purchases come in through the Netflix Conversions API (CAPI) and Netflix Pixel. They are matched to profiles by identity resolution and reported in aggregate under privacy controls.

## 3. Impact — potential & realized

**Realized (reported by the source).**

Netflix says the large majority of lift experiments run since ghost ads launched in Q4 2025 have met the quality bar on all three monitoring metrics. The post gives no lift numbers, no variance or precision figures, and no comparison against non-experimental baselines.

**Potential.** The post describes pre-flight planning that learns from an advertiser's past experiments, mid-flight optimisation (most campaigns need 2+ weeks, but early segment-level signals can suggest adjustments, and creative experimentation infrastructure is in progress), and post-flight reports benchmarked against aggregated peers, with privacy guardrails so no partner can infer another's performance.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A textbook design done in the live auction, with the monitoring that makes it trustworthy

Ghost ads go back to Johnson, Lewis & Nubbemeyer's work at Google. The interesting choices here are running them in the live auction instead of a simulated one, and the operational layer: cumulative SRM-style checks that should go to zero, plus an ecosystem rpSRM median that catches auction changes affecting all experiments at once. The Brand Lift weighting is a sensible piece of survey statistics, and a reminder that a clean randomised design can still give a biased estimate once the outcome is only observed for a self-selected group. The post gives no effect sizes, precision gains or validation against geo tests, so treat it as an architecture post. For a DS team, the takeaway is the eligibility-vs-exposure framing and the "log the counterfactual impression at the same moment as the real one" rule.

### Similar / related work

- [**Harnessing the Power of Geo-Experimentation: How Mercado Libre Measures the Effectiveness of Its Third-Party Media Strategies Using GeoLift**](2026-09-13-mercadolibre-geo-experimentation-geolift.md) (in this bank) — the geo-based alternative Netflix calls slow: synthetic-control geo tests for media incrementality.
- [**Measuring Gift Card Program Incrementality via Causal Data Fusion**](2026-10-07-arxiv-airbnb-gift-card-incrementality-data-fusion.md) (in this bank) — Airbnb's incrementality measurement when a clean user-level holdout isn't available.
- [**Correcting for Differential Nonresponse Using Past Election Data**](2026-11-25-arxiv-differential-nonresponse-past-election-correction.md) (in this bank) — a different correction for the same survey non-response problem Brand Lift reweights away.

### Jargon buster

- **Ghost ads** — A control-group technique that records when the focal ad *would* have been shown, without showing it, so exposed-treated users can be compared with would-have-been-exposed controls.
- **Eligibility vs exposure effect** — The eligibility effect (intent-to-treat) is diluted by users who never saw the ad. The exposure effect is what advertisers pay for.
- **SRM (sample ratio mismatch)** — When the observed split between arms differs from the designed split, usually a sign of a logging or assignment bug.
- **Non-response bias** — Survey respondents differ from non-respondents, so unweighted respondent averages can misstate the effect for the whole exposed population.
- **Inverse propensity weighting** — Weighting each respondent by 1 / (probability of ending up in the observed sample given covariates) so the weighted sample resembles the target population.
