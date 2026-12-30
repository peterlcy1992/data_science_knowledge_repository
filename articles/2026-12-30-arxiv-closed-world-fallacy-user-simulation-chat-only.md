---
id: arxiv-closed-world-fallacy-user-simulation-chat-only
title: "The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses"
source: "arXiv (cs.IR) — Iannelli & Ai (Scrunch AI)"
url: "https://arxiv.org/abs/2612.45938"
published: "2026-12"
added: "2026-12-30"
category: llm-genai
tags: [user-simulation, llm-evaluation, conversational-search, proper-scoring-rules, calibration, placebo-tests, clickstream-panel, behavioral-validation, baselines]
novelty: 4
sourced_via: "full-text fetch"
---

# The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses

**Source:** [arXiv (cs.IR) — Iannelli & Ai (Scrunch AI)](https://arxiv.org/abs/2612.45938) · Published 2026-12 · Added 2026-12-30
**Category:** LLMs & Generative AI · **Tags:** `user-simulation`, `llm-evaluation`, `conversational-search`, `proper-scoring-rules`, `calibration`, `placebo-tests`, `clickstream-panel`, `behavioral-validation`, `baselines`

## TL;DR

Teams increasingly test AI assistants with simulated users, and check those users only on what they do inside the chat. This paper links real people's assistant chats to their web activity to see what that misses. People searched for the same task within a day of 41% of chat exits. Two language models prompted to act as users searched after more than 90% of exits, and both forecast people's next actions worse than simple base rates. With a revised prompt, one of them matched the base rate when only the chat was scored, then lost clearly once search was scored too.

## 1. Business context

- **The practice.** Testing an assistant on real people is slow, so teams simulate users with language models. Realism is usually checked by asking a judge or classifier to tell real chats from simulated ones.
- **The blind spot.** Suppose two people get the same answer and neither replies. One is satisfied. The other checks the answer with a web search and finishes there. The chat log looks the same for both.
- **The name.** Assuming the task ends when the chat ends is what the authors call the closed-world fallacy.
- **How common it is.** The authors coded 30 sources chosen by hand. None of the 24 simulators, benchmarks, toolkits or industry systems among them followed users outside the system.

## 2. Technical details

**Data.** A US panel whose members consented to having assistant chats and web activity recorded together. Panel and group sizes are not disclosed.

**Two studies that ask different questions**

| | Study 1 | Study 2 |
|---|---|---|
| Period | July to September 2026 | 5 October to 29 November 2026 |
| Assistants | ChatGPT on desktop | Several, on desktop and iOS |
| Starting point | An exit: 30 minutes with no user message | A randomly drawn assistant response |
| Outcome | Return to the chat, and same-task search, within 24 hours | First recorded event within 60 minutes, in six categories |
| How search is tied to the task | AI judges checked against a human annotator | Shared words with the chat, against a placebo |

**Making sure a search belongs to the task.** People who are online tend to do many things at once, so the authors added controls:

- the same person's searches on another active day
- the same time window, but a different task of that person
- another person's conversation, as a placebo in Study 2

**The simulated users.** Two models, gpt-oss-120b and DeepSeek V3.2, read the full conversation and listed what they would do over the next day, in the chat and on the web. Each ran with an original prompt and an "empty-day" prompt. The second adds that many people do nothing related afterwards.

**The baselines.** One is the plain base rate from training data. Others use the person's own past behaviour.

**Scoring.** Forecasts are scored with log loss and the Brier score, which reward honest probabilities. Several rules were fixed before the analysis was run. The paper marks which results are exploratory.

## 3. Impact — potential & realized

**Realized: the task often continues elsewhere**

- Same-task search followed 41% of the held-out exits (95% interval 30 to 52). A separate human-labelled sample gives bounds of 24% to 41%.
- Most of those people also came back to the chat. Even when the log records the return, it misses the search.
- In hours when people sent no message, 16.9% had a linked search or retailer visit. The placebo was 5.0%, an excess of 12.0 points.

**Realized: prompted simulators search too much**

| Share of exits followed by same-task search | Original prompt | Empty-day prompt |
|---|---|---|
| DeepSeek V3.2 | 96.7% | 64.2% |
| gpt-oss-120b | 92.6% | 49.4% |
| Real people | 41% | 41% |

Two added sentences moved the rate by 32 and 43 points. So how realistic a simulator looks depends on its prompt as well as its model.

**Realized: chat-only scoring hides the error**

- With the empty-day prompt, gpt-oss tied the base rate on the chat alone (difference 0.01, interval −0.07 to 0.10).
- Once search was scored, it lost by 0.28 nats per exit (0.07 to 0.48).
- Its average search rate looked fine. The pattern did not: it searched in 89% of its returns to chat, against 51% for people.

**Realized: a person's own history helps**

- In Study 2, a model using each person's earlier outcomes had the best Brier score, 0.684. Always predicting the overall shares scored 0.742 (lower is better).
- The gain over a model with only recent activity and the conversation was small, 0.008.

**Realized: realism detectors can miss individual errors (exploratory)**

- The authors shuffled off-chat actions between similar people. Averages stayed exactly right while individuals were wrong.
- Three detectors barely registered the change, if at all. A proper score built on the person's history had 41 points more power.
- Giving the detectors that model's forecasts recovered 92% of the gap. The advantage came mostly from knowing the person, not from the type of test.

**Limits stated by the authors**

- The panel is not a random sample, and it covers one country for two short periods.
- Study 2's tests of the language models on held-out people come only from a pilot, because no model did well enough to enter the main test.
- Silence is read neither as satisfaction nor as failure.
- The authors work for a company that sells analytics on how assistants mention brands. They say no result depends on a product.

**Potential.** The paper ends with a nine-item reporting checklist. It includes what off-chat activity was observed, how links were checked, and a comparison with both a base rate and a person-history model.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a boring baseline and a wider lens expose the simulator

**What is new.** Search researchers have known for years that leaving a results page is not the same as giving up or being satisfied. The new part is testing simulated users against linked behaviour outside the product, with controls and proper scoring.

**The same mistake sits in many dashboards.** "The user did not come back" is often counted as resolved. That covers chatbot containment, help-centre deflection and one-and-done sessions. This paper is a good argument for reporting such a number as "no further contact seen here".

**The part I would copy first** is the comparison with the base rate. A simulator that writes convincing messages can still know less about behaviour than one number from last month's logs. It takes an hour to check.

**Where I would be careful**

- *41% is the top of the range.* The human-labelled bounds start at 24%, and the cheaper AI judge found 18%. Quote the range.
- *Same-task search was just as common the day before the chat (16.5%, against 14.2% after).* Search surrounds these tasks. The data do not show that the chat caused the search.
- *Two models and a few prompts were tested.* A model fine-tuned on real behaviour might do better.
- *Undisclosed panel sizes* make the precision hard to judge from outside.

**What to do on Monday.** Take one metric where silence counts as success. For a sample of those sessions, check what the same users did in the next 24 hours in any other channel you can see. If you use simulated users, score them against last month's base rate before trusting anything they tell you.

### Similar / related work

- [**Straight to the Product: What Online Retailers Miss When Shoppers Ask AI First**](2026-11-26-arxiv-straight-to-the-product-ai-assistant-shopping-attribution.md) (in this bank) — the same company on store visits that follow an assistant's answer
- [**UserArena: Benchmarking Interactive User Simulation for Long-Horizon Shopping Agents**](2026-10-23-arxiv-userarena-user-simulation-shopping-agents.md) (in this bank) — a benchmark for simulated shoppers
- [**A Simulation and Evaluation Flywheel to Develop LLM Chatbots**](2026-09-18-doordash-simulation-evaluation-flywheel-llm-chatbots.md) (in this bank) — simulated customers used to develop a production chatbot

### Jargon buster

- **User simulator** — A program, often a language model, that plays the customer so an assistant can be tested without people.
- **Base rate** — How often something happens overall, used as the simplest possible forecast.
- **Proper scoring rule** — A score for probability forecasts that is best when you report what you really believe. Log loss and Brier are examples.
- **Nat** — The unit of log loss when natural logarithms are used.
- **Placebo comparison** — Repeating the measurement where no real link should exist, to see how much appears by chance.
