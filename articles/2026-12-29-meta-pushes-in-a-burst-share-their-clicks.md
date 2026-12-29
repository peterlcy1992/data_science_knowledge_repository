---
id: meta-pushes-in-a-burst-share-their-clicks
title: "Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification Filter"
source: "arXiv (cs.IR) — Liu & Narasimhan (Meta); WSDM '27"
url: "https://arxiv.org/abs/2612.44087"
published: "2026-12"
added: "2026-12-29"
category: experimentation-causal
tags: [notifications, micro-randomized-trial, substitution, incrementality, carryover, off-policy-evaluation, observational-bias, meta]
novelty: 4
sourced_via: "full-text fetch"
---

# Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification Filter

**Source:** [arXiv (cs.IR) — Liu & Narasimhan (Meta); WSDM '27](https://arxiv.org/abs/2612.44087) · Published 2026-12 · Added 2026-12-29
**Category:** Experimentation & Causal Inference · **Tags:** `notifications`, `micro-randomized-trial`, `substitution`, `incrementality`, `carryover`, `off-policy-evaluation`, `observational-bias`, `meta`

## TL;DR

Notification systems credit each push with the clicks it receives. Meta randomly withheld a small share of pushes and watched what happened to the clicks. When another push followed within a minute, 60% of the withheld push's clicks went to later pushes instead. So such a push really adds only 40% of the clicks it is credited with. The effect of one push on the next fades within one to two hours, whereas ordinary logs suggest many hours.

## 1. Business context

- **The decision.** Too many pushes lead people to ignore them or turn them off. A filter must therefore cut some, ideally the ones that add the fewest clicks.
- **The problem.** Pushes arrive in bursts: a busy comment thread, a run of mentions, a live video. Within a burst, a click on one is often a click another would have received.
- **Why logs cannot settle it.** Pushes in bursts get fewer clicks. Either the earlier push took the click, or burst content is less interesting to begin with. Logs look the same in both cases.

## 2. Technical details

**The experiment.** For a random set of users, every push the filter scores is withheld with a small fixed probability. The analysis covers twelve days and billions of scored pushes, with a check on five later days. The withholding rate itself is not disclosed.

**Three things it measures**

- *Recovered share:* of the clicks lost by withholding a push, how many show up on pushes in the next hour.
- *Gap penalty:* how much a sent push lowers clicks on the next one, by the time between them.
- *Pair effect:* whether removing two neighbouring pushes costs more than the two single removals added together.

**Main assumption.** Withholding a push does not change which later pushes are triggered. The authors found small imbalances and judged them too small to explain the results.

**The proposed rule.** Rank pushes for removal with three inputs: a coarse version of the filter's score, the time since the previous candidate push, and whether that push had the same type (such as comment or mention).

## 3. Impact — potential & realized

**Realized: measured with randomization**

| Time to the next push | Withheld push's clicks recovered | Lift in clicks on the next push |
|---|---|---|
| Under 1 minute | 60% | +26% (10 seconds to 1 minute) |
| 1–5 minutes | 22% | +14% |
| 5–60 minutes | 6% | +6.6% |
| 1–2 hours | — | +1.0% |

- **Overall it is small.** Across all pushes only 6% of lost clicks are recovered, because most clicks go to pushes with nothing following within the hour.
- **Logs mislead.** At one to two hours, logs still show 35% of the peak penalty. The randomized estimate shows 5%.
- **Same type matters more than same content.** The lift on the next push is 21% when both have the same type and 8% when they differ.
- **Cutting whole bursts costs more than it seems.** Removing two pushes less than 10 seconds apart loses 66% more clicks than the two single removals combined.

**Realized: offline only.** When cutting 10% of delivered pushes, adding gap and type to the coarse score loses 44% fewer clicks than the coarse score alone. At a 30% cut the saving is 16%.

**Potential.** The authors advise thinning same-type pushes that arrive within five minutes of each other. They see no need to space pushes hours apart.

**Limits stated by the authors**

- Only push clicks are measured, not people turning notifications off.
- The rule was not compared with the filter's full score and was not tested live.
- A withheld push still appears inside the app, and some recovered clicks may reflect how taps on stacked pushes are credited.
- One registered prediction failed: the effect beyond two hours was slightly negative instead of zero.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a clean measurement of something most notification teams only guess at

**What is new.** Withholding messages at random is standard for measuring one push's value. Using the same data to measure how neighbouring pushes interact, second by second, is rarer. The gap between logs (many hours) and experiment (one to two hours) is a strong example of why spacing rules built from logs tend to be too cautious.

**Where else this applies.** Marketing e-mails sent the same morning, promo banners on one page and retargeting ads in one session all compete for the same click. Adding up per-message credit overstates their total value. Adding up per-message *removal* effects understates what you lose by cutting several at once.

**Where I would be careful**

- *The baseline is a simplified score.* Five bins of a score is a weak opponent. The live filter may already know some of this.
- *Clicks are not the goal.* The main reason to send fewer pushes is fatigue and opt-outs, which this study does not measure.

**What to do on Monday.** If you already hold out a random share of messages, you can run the recovered-share calculation today. Take withheld messages that were followed quickly by another, and check how many of the lost clicks reappear on the follow-ups.

### Similar / related work

- [**To Catch an Uplift: Measuring the Impact of Ads on Netflix**](2026-12-08-netflix-ghost-ads-measuring-ad-uplift.md) (in this bank) — also withholds at the moment of delivery to measure what an exposure really adds
- [**Personalized Marketing at Scale: Uber's Out-of-App Recommendation System**](2026-09-19-uber-out-of-app-marketing-personalization.md) (in this bank) — the ranking side of push and e-mail
- [**Should I Send This Notification? Optimizing Push Notifications Decision Making by Modeling the Future**](https://arxiv.org/abs/2202.08812) — learns a send policy from logs, cited by the authors

### Jargon buster

- **Substitutes** — Two things that serve the same need, so more of one means less of the other.
- **Incremental clicks** — Clicks that would not have happened without the push.
- **Micro-randomized trial** — An experiment that randomizes each individual decision, here each push, instead of each person once.
- **Offline evaluation** — Estimating how a rule would have done using past data, without running it live.
