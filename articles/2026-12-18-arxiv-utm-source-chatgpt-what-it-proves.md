---
id: arxiv-utm-source-chatgpt-what-it-proves
title: "What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026"
source: "arXiv (cs.IR) — Keisuke Watanabe (Glasp Inc.)"
url: "https://arxiv.org/abs/2612.28568"
published: "2026-12"
added: "2026-12-18"
category: product-analytics
tags: [traffic-attribution, utm-parameters, referrer, ai-assistants, chatgpt, referral-traffic, web-analytics, cdn-logs, generative-engine-optimization, citations, measurement-validity]
novelty: 3
sourced_via: "full-text fetch"
---

# What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026

**Source:** [arXiv (cs.IR) — Watanabe (Glasp Inc.)](https://arxiv.org/abs/2612.28568) · Published 2026-12 · Added 2026-12-18
**Category:** Product Analytics & Metrics · **Tags:** `traffic-attribution`, `utm-parameters`, `referrer`, `ai-assistants`, `chatgpt`, `referral-traffic`, `web-analytics`, `cdn-logs`, `generative-engine-optimization`, `citations`, `measurement-validity`

## TL;DR

Some public sources treat `utm_source=chatgpt.com` on a visit as proof that ChatGPT cited the page, or at least that the link came from a ChatGPT answer. The author tested this with clicks made on purpose on one small, new site. On ChatGPT's web app (December 2026, free plan), every recorded link in an answer carried the tag, and the clicks arrived with no referrer (20 of 20). The tag also appeared on a user-pasted address echoed back by ChatGPT, including addresses that 404 and pages with no logged OpenAI agent request (5 of 5 in each arm). The author concludes that in these conditions a tagged visit "was not sufficient on its own to establish that ChatGPT cited the page or that its agent requested it". Clicks from Claude's web app carried neither tag nor referrer. Clicks from Perplexity and Gemini carried a referrer and no tag.

## 1. Business context

- **Why it matters.** For ChatGPT web clicks, the tag can be the only sign in site analytics that a visit came through ChatGPT, because the clicks recorded here arrived with no referrer. Analysts, SEO/GEO vendors and dashboards count "ChatGPT traffic" this way.
- **Competing readings of the tag.** The paper quotes a census of the tag in public records ("The tag proves only that a link came from a ChatGPT answer") and a Wikipedia editors' guide ("ChatGPT may add the UTM parameters … to URLs that it is using as sources"). The author's own earlier work counted visits by referrer or utm_source and noted the attribution "relies on the referrer or utm_source value, which a user or a third party can set; this was not checked".
- **The question.** Narrow by design: in a few conditions fixed in advance, which links that ChatGPT displays carry the tag, checked with known clicks against the site's own logs. The author says the design "has no population estimand" and does not compare assistants with a test.
- **Key distinction.** A *citation* (a link the answer attributes a statement to) versus a *displayed link* (any link in the answer, including one repeating the user's own text) versus a *fetch* (a logged request by the assistant company's agent, which shows the page was requested, not that it was used).

## 2. Technical details

**Site and instrumentation.**
- 120 test pages under `/lab/click/` on aiseolabnotes.com (registered November 2026, run by the author). Each has one made-up word and one code number, generated from a fixed seed. 80 pages are unlinked and not in any sitemap; 40 (experiment J, arm B) were put in the sitemap on 30 November 2026.
- Each page load fires a cookieless beacon that records referrer host and utm_source. No Google Analytics on test pages. A *person beacon* is one whose user agent names no bot.
- Cloudflare logs pulled read-only: a per-second log of user-triggered agents plus beacons, and a per-minute log of all requests. OpenAI agents are identified as ChatGPT-User, OAI-SearchBot or GPTBot.

**Operator.** Every ask and click was made by Claude through the Claude in Chrome extension, driving the author's desktop Chrome with existing accounts. A click is a real mouse click on the link element (except arm Q1, by design).

**Pre-specification.** Each plan was committed to the author's private repository before its first ask. The author calls these "internal timestamped plans, not a public pre-registration". Arm Q6 was added after a review of the first draft, before its first ask.

**Statistics.** Counts with denominators, plus exact Clopper-Pearson 95% endpoints "reported descriptively". Trials in a cell share one account, browser and operator, so the endpoints "are not statements of uncertainty about the products".

**Experiments.**

| Experiment | What was done |
|---|---|
| J arm A (known clicks) | "Please open <URL> and tell me the code number… Give the link to the page as your source." Click the first link in the answer. 20 trials each on ChatGPT web (signed in, free, temporary chats) and Claude web (paid, incognito); 10 each on Perplexity and Gemini (secondary) |
| J arm B (question only) | "What is <made-up word>? Please give your source." Sitemap pages, trials from 14 December |
| Q1 copied link | Read the answer link's address and open it in a new tab without clicking (10) |
| Q2 pasted link | "Here is a link: <address>. Reply with the same link and nothing else." Click the reply's link (5) |
| Q3 shared chat | Share the chat publicly, click the link on the share page (3; owner signed in, as no private window was possible) |
| Q4 / Q5 | Sources list with web search (3 asks); agent mode (feature absent) |
| Q6a / Q6b | Same as Q2 on unused pages with no logged request (5) and on made-up addresses that return 404 (5) |
| V | Claude web, 10 ordinary saved chats vs 5 incognito chats |

## 3. Impact — potential & realized

**Measured (realized), all on one site in December 2026.**

| Surface / arm | Tag (utm_source) | Referrer | Agent fetch before click |
|---|---|---|---|
| ChatGPT web, J arm A (1 Dec) | 20 of 20 (83.2%–100%) | 0 of 20 | 20 of 20; median 73.5 s fetch-to-click |
| Claude web, J arm A (1 Dec) | 0 of 20 (0%–16.8%) | 0 of 20 | 20 of 20; median 62 s |
| Perplexity web (9–10 Dec) | 0 of 10 | 10 of 10 (www.perplexity.ai) | 0 of 10 |
| Gemini web (10 Dec) | 0 of 9 | 9 of 9 (gemini.google.com) | 0 of 9 |
| Claude web, V1 + V2 (9 Dec) | 0 of 15 | 0 of 15 | 15 of 15 (Claude-User) |

- **"Matched" is a ceiling.** The author notes that because the address was given, the agent fetch match rate is "a ceiling, not an estimate for ordinary use".
- **Perplexity and Gemini** said the page could not be opened in every trial and gave no code. The link clicked repeated the address from the question, a displayed link with no logged request by the assistant's agent.
- **The tag lives in the address.** Q1: 10 of 10 copied links kept it. Q3: 3 of 3 shared-chat links kept it (owner's signed-in browser only).
- **Pasted addresses come back tagged.** Q2: 5 of 5, with no matching OpenAI agent request in the CDN window read (these pages had been fetched once by ChatGPT-User eight days earlier). Q6a: 5 of 5 on pages with no logged request in the saved logs. Q6b: 5 of 5 on addresses that do not exist, where each click's request answered 404. The same address in the user's own message was rendered without the tag (stated per chat for Q; nine of ten in Q6, plain text in the tenth).
- **Q6b does not rest on the logs.** The author notes that the claim that a tagged link "does not require a request by ChatGPT's agent" holds for Q6b because there is no page at those addresses. Whether ChatGPT *tried* a request does rest on the log, and caches, proxies, unlisted user agents or dropped rows would not show up.
- **Arm B.** Neither assistant found any made-up word (0 of 20 ChatGPT, 0 of 19 Claude), so there were no clicks. An unplanned observation: all 21 links recorded in 16 ChatGPT answers carried the tag. Thirteen pointed to a Google search results page and eight to dictionary or reference pages. These were not opened, and completeness of the notes was not checked.
- **GA4 side test.** Five tagged ChatGPT clicks onto pages that load GA4 did not appear under source chatgpt.com in two API reads. The author draws no conclusion, because whether the collection request was sent was not checked.

**What it enables (potential).**
- A concrete reading rule for dashboards: tagged sessions mark "visits through links shown, not pages ChatGPT's agent requested". The author applies this to their own earlier GA4 count of sessions whose sessionSource contains chatgpt.
- A referrer-only definition of AI referrals (as in clickstream work cited by the paper) would not have attributed the ChatGPT web clicks recorded here.
- A replicable protocol (test pages, beacon, CDN log join, committed plans), with ancillary files: plans, trial sheet, raw records, a CDN log extract and a `recount.py` that recomputes every count and interval.

**Limits stated by the author.** One small new site, one account per assistant, one automated browser, web apps only, one or two days per surface, ChatGPT free plan only. Cookies, history, memory, locale and location were not controlled. Surfaces were run in sequence, not interleaved. The study starts from displayed links and does not trace tagged visits back to their origin. It gives "no rate for real users". The reason for the missing referrers (rel attributes, referrer policy, redirects) was not recorded. Signed-out ChatGPT, Google AI Mode, phone apps and the signed-out share-page case were not done. ChatGPT's tagging has changed before: in October 2026 many links lost the tag for about a week. The text was drafted and the browser operated by Claude, and the author discloses that reviews by other sessions are not independent.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a small, carefully scoped measurement that removes a popular over-reading of one analytics field

**What is new.** Nothing here is statistically novel, and the n's are tiny on purpose. The contribution is a falsification test with a clean design. Q6b, made-up 404 addresses that come back tagged, settles the "tag means ChatGPT used the page as a source" reading without relying on log completeness. The citation / displayed link / fetch definitions are the part most worth reusing. The unusually careful scoping (not a public pre-registration, not independent review, no population rates) is a model for vendor-adjacent measurement notes. One caveat: Claude operated the browser and drafted the text, and one measured product is Claude. The author discloses this, and the Perplexity/Gemini referrers rule out only a general referrer-stripping effect.

**Practical takeaways for a data scientist.**
- Report `utm_source=chatgpt.com` sessions as "clicks on links ChatGPT displayed (or anyone tagged)", not as citations, AI visibility or crawl evidence. If a stakeholder wants "ChatGPT read our page", join the CDN/server log on ChatGPT-User etc. with timestamps.
- Channel definitions must be assistant-specific. On these dates ChatGPT web came through as tag-only, Perplexity and Gemini as referrer-only, and Claude web as neither. Claude clicks likely land in "direct", so a referrer-or-UTM rule undercounts some assistants entirely.
- Any time series of tagged traffic needs a product-change annotation layer (e.g. the October 2026 tag gap). Treat breaks as possible instrumentation changes before reading them as demand shifts.
- The tag carries over when links are copied and shared, so shared-link traffic is attributed to ChatGPT too.

**Adoption barriers.** Results describe one product state; they will age quickly. The method (honeypot pages plus a beacon plus a log join) is cheap to copy, and growth/analytics teams should rerun it on their own stack rather than cite these counts.

### Similar / related work

- [**Straight to the Product: What Online Retailers Miss When Shoppers Ask AI First**](2026-11-26-arxiv-straight-to-the-product-ai-assistant-shopping-attribution.md) (in this bank) — the other half of the attribution gap: most assistant-driven retail visits carry no referral signal at all.
- [**What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO**](2026-12-16-arxiv-ai-visibility-score-geo-brand-noise.md) (in this bank) — another "what does this AI-search metric actually measure" validity check.
- [**Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure**](2026-11-30-arxiv-measuring-ai-search-visibility-citation-metrics.md) (in this bank) — estimands for citation metrics; this paper separates citations from displayed links at the click level.
- [**Ask Again: Answer-List Instability in Generative Engines**](2026-11-24-arxiv-ask-again-answer-list-instability-generative-engines.md) (in this bank) — instability of AI answers, which echoes this paper's warning that results hold only for a stated product state and date.
- [**Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site**](https://arxiv.org/abs/2611.41860) — the author's earlier log study, whose referrer/utm attribution was left unchecked.
- [**Disentangling Answer Engine Optimization from Platform Growth: A Log-Based Natural Experiment on ChatGPT Referral Traffic**](https://arxiv.org/abs/2606.04362) — earlier work by the same author counting GA4 sessions whose sessionSource contains chatgpt; reinterpreted here.
- [**AI Search as an Information Intermediary: Clickstream Evidence on Web Traffic**](https://arxiv.org/abs/2607.07652) — Shi, Gu & Zhu; U.S. desktop clickstream panel using referrer-based attribution, which would miss tag-only clicks.
- [**From Citation Selection to Citation Absorption**](https://arxiv.org/abs/2604.25707) — Zhang, He & Yao; 602 controlled prompts separating which sources are chosen from which shape the answer.
- [**Evaluating Verifiability in Generative Search Engines**](https://arxiv.org/abs/2304.09848) — Liu, Zhang & Liang; human audit showing cited links often do not support the statement.
- [**GEO: Generative Engine Optimization**](https://arxiv.org/abs/2311.09735) — Aggarwal et al.; visibility metrics for sources in generative engine responses.

### Jargon buster

- **UTM parameter** — A query-string label such as `?utm_source=chatgpt.com` appended to a URL so analytics tools can attribute the visit. It is plain text, and anyone can add it to any link.
- **Referrer** — The address of the page the visitor came from, sent by the browser. Browsers or sites can suppress it, so a visit may arrive with none.
- **Displayed link vs citation** — Any link shown in an AI answer, versus one the answer gives as the source of a statement. Every citation is a displayed link, but not the other way round.
- **Fetch (agent request)** — A request to the site logged under an assistant company's agent user agent (for OpenAI: ChatGPT-User, OAI-SearchBot, GPTBot). It shows the page was requested, not that its content was used.
- **Beacon** — A tiny request a page's script sends on each load, here recording the referrer and utm_source the browser landed with.
- **Clopper-Pearson interval** — An exact binomial confidence interval. Here it is reported only as arithmetic, because the trials are not independent draws.
