---
id: arxiv-habitsim-habit-aware-llm-user-simulation
title: "HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation"
source: "arXiv (cs.IR) — Yi, R. Wang, Xu, C. Wang, Chen, Zhan, Liu & W. Wang (USTC, Renmin University of China, Kuaishou Technology)"
url: "https://arxiv.org/abs/2612.21573"
published: "2026-12"
added: "2026-12-16"
category: personalization-recsys
tags: [user-simulation, llm-simulator, short-video, watch-time, habit-formation, grpo, reward-modeling, denoising, shrinkage, offline-evaluation, cold-start, kuairec, kuaishou]
novelty: 3
sourced_via: "full-text fetch"
---

# HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation

**Source:** [arXiv (cs.IR) — Yi, R. Wang, Xu, C. Wang, Chen, Zhan, Liu & W. Wang (USTC, Renmin University of China, Kuaishou Technology)](https://arxiv.org/abs/2612.21573) · Published 2026-12 · Added 2026-12-16
**Category:** Personalization & Recommender Systems · **Tags:** `user-simulation`, `llm-simulator`, `short-video`, `watch-time`, `habit-formation`, `grpo`, `reward-modeling`, `denoising`, `shrinkage`, `offline-evaluation`, `cold-start`, `kuairec`, `kuaishou`

## TL;DR

HabitSim is an LLM user simulator for short-video feeds. It generates a whole session's watch-time trajectory and is trained (SFT, then GRPO) against a reward taken from economic habit-formation theory: average per-video gratification minus a quadratic penalty for straying from the user's historical consumption level. The reward is fitted to a denoised click × completion target, and population and per-user fits are blended by held-out fit and history length. On THU and KuaiRec it beats watch-time predictors and LLM simulators on held-out trajectories (THU session MAE 1.76 vs 2.65 for SFT). Fidelity is measured against logged behaviour only; the authors leave validation against live A/B tests as future work.

## 1. Business context

- **The promise of simulation.** LLM user simulators let teams test and iterate recommendation strategies "without costly online experiments" and "without reliance on expensive real-user experiments". This is the classic RecSim-style motivation of pre-screening policies offline and saving live traffic for the best candidates.
- **Why short video is hard.** Users watch many videos per visit, interests shift during scrolling, and consumption intensity persists across sessions. A simulator that treats each session independently drifts when rolled out over many steps.
- **The gap the authors target.** Prompt-based simulators (Agent4Rec, RecAgent, CSHI) and post-trained ones (DyTa4Rec, UserMirrorer) "largely optimize isolated item decisions or token-level step predictions". Where cross-session information is used, it is "supplied as input… rather than encoded in the training objective".
- **The empirical motivation (THU logs).**
  - Session-level engagement of two random sessions from the *same* user correlates at Pearson ρ = 0.484; across *different* users, ρ = −0.005.
  - Within-user L2 divergence between sessions (mean 0.608) is lower than between-user divergence (0.693, p < 0.001), with wide dispersion across users. The authors read this as heterogeneous habit strength.
- **How a data scientist would use this.** A simulator like this sits between offline metrics and an A/B test, in three possible roles:
  - **Pre-screening:** roll candidate feed policies through it to see which deserve live traffic.
  - **Diagnosis:** analyse how a policy shifts fitted behavioural parameters.
  - **Augmentation:** generate synthetic interactions for cold-start training.

  Its value as a *substitute* for experiments depends entirely on fidelity, so how that fidelity is measured (Section 3) is the part to read most carefully.

## 2. Technical details

**Task.** Given a user's prior session trajectories H<s and the current session's video list I_s, generate the watch-time trajectory. Consumption intensity is C = log10(1 + watch time).

**Habit-aware reward (fitted offline).**
- **Within-session gratification:** u(C, S) = aC − bC² + γ·C·S, where S is accumulated within-session consumption, updated as S ← (1 − δ)S + C. With b ≥ 0 this gives diminishing marginal returns.
- **Habit stock:** H_s = λH_{s−1} + (1 − λ)·(mean intensity of the previous session), an exponential smoothing of past sessions.
- **Habit penalty:** B_s = −η(C̄_s − θH_s)², the squared gap between this session's mean intensity and a history-anchored reference θH_s.
- **Per-video score:** r = u + B_s. The session return averages these scores, so the habit term counts once and its weight "does not change mechanically with session length".
- **Why quadratic, not linear.** In GRPO, a linear habit term would cancel when the group mean is subtracted (all rollouts share H_s). The quadratic keeps the 2ηθ·H_s·C̄_s interaction, so past consumption can change how rollouts rank. The sign of θ (with η > 0) distinguishes intertemporal complementarity from satiation (Becker & Murphy).
- **Fitting.** Parameters ψ = (a, b, γ, η, θ) are estimated by constrained nonlinear least squares (b, η ≥ 0) against an engagement target.

**Denoising module.**
- **Raw target:** y = click × completion ratio.
- **Smoothed target:** a multi-task model (shared Neural Factorization Machine encoder with two MLP towers, ESMM-style) predicts click probability (BCE loss) and expected completion (MSE loss) from user, item and session-context features. The product c̃·l̃ becomes the low-variance regression target.
- **Rationale:** per-user histories are short, so outliers from mis-taps and interruptions "can disproportionately distort least-squares fitting".

**Hybrid (reliability-weighted) reward.**
- **Global fit:** ψ^(g) on pooled sessions.
- **Personalised fit:** ψ_u^(p) per user, with L2 shrinkage toward ψ^(g).
- **Blend:** R = (1 − ω_u)·r^(g) + ω_u·r^(p), with ω_u = clip(R²_val, 0, 1) · m_u/(m_u + κ).
  - R²_val is measured at session level on the user's held-out validation sessions, relative to the user's training-session mean.
  - m_u is the user's number of training sessions.
  - ω_u = 0 when history is insufficient or the personal model does not beat the training mean.
- **Storage:** only "several scalar coefficients" per user.

**Simulator training.**
- **Backbone:** Qwen2.5-7B-Instruct with LoRA, trained in the VeRL framework on 4 A100s.
- **SFT warm-up:** one epoch autoregressively predicting the transformed watch-time sequence.
- **GRPO:** one epoch. K rollouts per (history, video list) are scored by both reward models, and returns are standardised within the group. One session-level advantage is assigned to every step, with a KL penalty toward the SFT reference.
- **Hyperparameters:** λ = 0.5, δ = 0.3; learning rate tuned in [1e-6, 1e-5], batch size in [4, 64].
- **Deployment:** the reward is used only during post-training, so there is "no additional reward-model inference at deployment".

**Data and protocol.**
- **THU:** 10,000 volunteers, 153,561 items, 1,019,568 interactions.
- **KuaiRec:** 1,411 users × 3,327 items, nearly fully observed, July–September 2020.
- **Split:** chronological per user, 80/20 by session, chosen so cross-session dependence is not "partly recoverable from the training data itself".
- **Session definition:** how sessions are delimited in each dataset is not spelled out beyond "a continuous session… (e.g., one hour)".

## 3. Impact — potential & realized

**How fidelity is evaluated.** All fidelity metrics compare generated watch time with *logged* held-out behaviour on the same video sequences:

| Metric family | What it measures |
|---|---|
| Video level | MAE and RMSE of predicted vs observed log consumption per video |
| Session level | MAE and RMSE of the *summed* log consumption over a session (sum-of-errors per session) |
| Distribution | Wasserstein distance between real and simulated consumption distributions |

All baselines use the same chronological split and targets, and LLM baselines are "treated as trajectory generators".

**Main results (Table 2, selected).**

| Method | THU video MAE | THU session MAE | THU WD | KuaiRec video MAE | KuaiRec session MAE | KuaiRec WD |
|---|---|---|---|---|---|---|
| TPM (best traditional on THU session MAE) | 0.9942 | 3.0574 | 0.5528 | 0.7221 | 4.1342 | 0.3543 |
| RecAgent | 0.7444 | 2.6803 | 0.2944 | 0.4462 | 3.4733 | 0.2613 |
| UserMirrorer | 0.6793 | 3.6998 | 0.4864 | 0.3065 | 3.7951 | 0.1925 |
| SFT (same backbone) | 0.6437 | 2.6475 | 0.3847 | 0.2129 | 1.8662 | 0.1083 |
| **HabitSim** | **0.6085** | **1.7571** | **0.1714** | **0.1972** | **1.6548** | **0.0951** |

- **Where the gain is.** It is largest at session and distribution level. Against SFT on THU, video MAE improves only modestly (0.644 → 0.609), while session MAE falls by about a third and WD by more than half.
- **Across backbones.** HabitSim cuts session MAE relative to SFT by 33.6% (Qwen2.5-7B), 30.0% (Falcon3-7B) and 26.4% (Llama-3.1-8B).

**Ablations (THU, session MAE / RMSE).**

| Variant | Session MAE | Session RMSE |
|---|---|---|
| Full HabitSim | 1.7571 | 2.7135 |
| w/o habit term | 2.2847 | 3.3162 |
| w/o GRPO (= SFT) | 2.6475 | 4.1163 |
| w/o SFT | 1.8690 | 4.1154 |
| w/o denoising | 1.9770 | 4.0353 |
| w/o hybrid reward | 2.3811 | 4.6018 |

The retention coefficient λ shows a U-shape with its best value at 0.5 (video MAE 0.608, session MAE 1.76).

**Downstream uses: the "substitute or complement to online experiments" claims.** Both are run on users and interactions "strictly disjoint" from HabitSim's training logs.
- **Offline policy analysis (MMR diversity reranking).** HabitSim rolls out trajectories under the original feed and under MMR reranking, and the habit-reference coefficient θ is re-fitted per category (13 categories).
  - In 11 categories θ moves toward zero (e.g., Car: 0.006 → 0.003); in Game and Animals it increases.
  - The authors caution that θ "alone cannot establish how strongly past consumption influences the simulated reward", because the interaction depends on 2ηθ.
  - No engagement-level outcome of the MMR policy is reported, and there is no comparison to a real MMR experiment.
- **Cold-start augmentation.** Only 5%, 10% or 20% of each user's real training interactions are retained. HabitSim-predicted completion rates label synthetic pairs (one synthetic per two real pairs) for BPR-trained NFM, DeepFM and WideDeep rankers. Evaluation uses reserved real interactions.
  - HabitSim-Aug gives the best AUC and NDCG@10 in every cell. For example, NFM at 5%: AUC 0.787 vs 0.538 (real only) vs 0.620 (rule-based augmentation).
  - Rule-Aug mainly helps at 5%.

**What is not established.**
- **No sim-to-real policy test.** The paper does not test whether policy rankings or effect sizes from the simulator match those from live A/B tests. The authors name "coupling offline simulator-guided policy iteration with live online A/B experiments" as the avenue "for closing the sim-to-real evaluation loop".
- **Narrow output space.** Outputs are limited to watch time. Likes, shares, comments and session exits are future work.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a clever, interpretable reward for session-level simulator training, but fidelity is shown only as log replay

**What's genuinely new.**
- **A structural economic model as the RL reward.** Using a Becker–Murphy-style habit-stock utility as the RL reward for an LLM simulator is a nice idea. It puts an interpretable, low-dimensional structural model *inside* the training objective instead of hoping a long context window captures cross-session regularity.
- **The details are thought through:**
  - the quadratic penalty, chosen so GRPO's group-mean subtraction doesn't cancel the history term;
  - length normalisation, so the habit term counts once per session;
  - empirical-Bayes-flavoured shrinkage, with a validation-R²-times-m/(m+κ) blend that a statistician will recognise.
- **The rest is standard.** SFT + GRPO + LoRA is off-the-shelf.

**The data-science caveat: is this a substitute for experiments?** Not yet, on this evidence.
- **Fidelity is predictive accuracy on logged sequences.** Every fidelity number is how well HabitSim reproduces held-out watch time *on the videos users were actually shown*. A simulator's value for policy evaluation lies in *counterfactual* fidelity: does it rank two feed policies the same way a live test would, with roughly the right effect size?
- **The MMR study is the counterfactual case, and it has no ground truth.** It reports shifts in a fitted parameter rather than an outcome a product team would ship on.
- **Gaming risk.** The simulator is trained to stay close to each user's habitual intensity. That is exactly the bias that could make it under-react to policies that genuinely change behaviour.
- **Cold-start results need a sanity check.**
  - The gains are large, but no seeds or intervals are reported.
  - The "Real" baseline is non-monotone in data (NFM AUC 0.647 at 10% vs 0.588 at 20%), which suggests high variance.
  - Labels come from a completion threshold applied to the same kind of quantity HabitSim was trained to predict.
- **Main tables also lack intervals.** No confidence intervals or seed variation are reported for Table 2 either.

**How I'd use it.** As a *complement*: a pre-screen that narrows candidate policies before an A/B test. Validate it the way UserArena did, by checking that the simulator reproduces the direction and rough size of at least one real controlled experiment before trusting it as a gate. The habit coefficients (θ, η per user) are a useful diagnostic in their own right, an interpretable "habit strength" segment variable.

**Likely adopters.** Short-video and feed platforms with long per-user histories. Kuaishou co-authored this paper.

### Similar / related work

- [**UserArena: Benchmarking Interactive User Simulation for Long-Horizon Shopping Agents**](2026-10-23-arxiv-userarena-user-simulation-shopping-agents.md) (in this bank) — validates a simulator offline against a controlled production A/B test, the sim-to-real check HabitSim leaves for future work.
- [**What Does Matching a Human Intervention Effect Establish? Benchmark Checks for LLM Simulations**](2026-11-23-arxiv-benchmark-checks-llm-simulations-zero-reference.md) (in this bank) — warns that "the simulation matches reality" tests can be passed trivially, which is relevant to how simulator fidelity should be judged.
- [**Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec**](2026-12-10-arxiv-reranking-weights-accuracy-budget-kuairec.md) (in this bank) — uses KuaiRec's near-full observation to audit offline diversity-reranking decisions, a ground-truth-based alternative to simulating MMR's effect.
- [**On Generative Agents in Recommendation (Agent4Rec)**](https://arxiv.org/abs/2310.10108) — prompt-based LLM-agent simulator, one of HabitSim's baselines.
- [**RecSim: A Configurable Simulation Platform for Recommender Systems**](https://arxiv.org/abs/1909.04847) — the hand-specified, parametric simulator tradition that HabitSim positions against.
- [**DeepSeekMath (GRPO)**](https://arxiv.org/abs/2402.03300) — source of the group-relative policy optimisation used for post-training.

### Jargon buster

- **Habit stock** — An exponentially smoothed summary of a user's past consumption intensity. In habit-formation economics it sets a reference level that today's utility is measured against.
- **GRPO (Group Relative Policy Optimization)** — An RL method that samples several outputs for the same input and scores each relative to the group's mean and spread, so no learned value network is needed.
- **Wasserstein distance** — How much "mass" must be moved to turn one distribution into another. Here it measures how far simulated watch-time distributions are from real ones.
- **Shrinkage toward the population** — Pulling per-user parameter estimates toward the global estimate, more strongly when a user has little data, to avoid noisy personal fits.
- **Sim-to-real gap** — The difference between how a policy performs in a simulator and how it performs with real users. It is the core risk when a simulator stands in for an online experiment.
