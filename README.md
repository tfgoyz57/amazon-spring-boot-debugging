# Amazon Spring Boot Debugging OA: What the MovieDB Task Tests, How Scores Are Weighted, and How to Prep in 2–4 Weeks (Format, Bug Types, Language Choice)

Amazon's online assessment for SDE and internship roles now runs in three parts: a 40-minute coding question, a 60-minute debugging task inside an existing backend application (you pick the framework at the start, and Spring Boot is one of the options), and a standard work-style/leadership assessment. The debugging part is new enough that most prep content hasn't caught up. Candidates who took the OA in 2026 describe the same shape: a fully deployed app called **MovieDB**, with 5–6 planted bugs, one of which involves a watchlist that silently fails to save. This article breaks down what that task actually asks, what self-reported score outcomes suggest about weighting, which language to pick, and how to spend the two to four weeks before your test date.

> **Quick take:** the DSA half of this OA rewards pattern recognition, and that's where structured drilling pays off. AlgoMonster's Pro Lifetime is currently listed at $189, down from $378, and the code **LEARNPATTERNS** takes another 10% off at checkout. 👉 [Check AlgoMonster's current lifetime offer](https://algo.monster/special-offer?fpr=li69)

## What the current Amazon OA looks like

Two 2026 candidate reports, one on Reddit and one on LeetCode's forum, line up on the structure:

1. **Coding question, 40 minutes.** One problem, 15 test cases on HackerRank.
2. **Backend debugging, 60 minutes.** You choose a backend framework before it starts. Spring Boot, Django, and Node.js have all appeared in candidate reports.
3. **Work Style / Leadership Assessment.** Standard Amazon behavioral questions built around Leadership Principles scenarios.

The third part rarely gets discussed because it's the one everyone knows how to handle. The first two are where the format has changed.

## The 40-minute coding question: a real example

One widely shared problem from mid-2026 was **Maximum Secure Delivery Logs**. You get an array `delivery_logs` where each value counts the logs belonging to one delivery unit, plus `k` warehouses. Each warehouse can hold logs from only one unit, a unit's logs can be split across warehouses, and after distribution the `k/2` warehouses holding the most logs are "compromised." You return the maximum number of logs that end up in secure warehouses.

The examples: `[3, 5, 9, 6]` with `k = 4` gives 9, because splitting the 9-log unit into 5 and 4 leaves secure warehouses holding 4 + 5 = 9. `[5, 5, 5, 5, 5, 5]` with `k = 4` gives 10.

The trap is that maximizing the big warehouses is pointless, since the largest half gets compromised anyway. Your real objective is maximizing the sum of the smaller half, which turns this into a sort-and-greedy problem.

Other candidates reported different questions: one involving BFS, greedy choices, and rectangle intersection; another a graph problem that a candidate described as requiring custom modeling rather than matching a known LeetCode template. Expect a modeling step, not a pattern match you can do on autopilot.

One platform quirk worth knowing: a candidate who failed 3 test cases found the input was declared as `int` while the tests fed `long` values, crashing HackerRank's pre-written `main()` with a `NumberFormatException`. He emailed his recruiter about it and heard back 7 days later that team matching had started. If something in the harness seems broken, document it and email your recruiter.

## The 60-minute debug task: inside MovieDB

Here's where the new format gets concrete. MovieDB is a complete application: users browse movies, rate and review them, discuss them, create watchlists, and add movies to those watchlists.

The headline bug: when a user adds a movie to a watchlist, the frontend shows a success message. When the user opens the watchlist page, the movie isn't there. Your job is to read the existing codebase, find the root cause, and fix the backend.

The investigation runs along the full request path:

**Controller → Service → Repository → Database → Response**

One candidate shared the inspection checklist that fits this shape, and it reads like a senior backend engineer's mental model:

- Are the correct watchlist and movie IDs being used?
- Is the relationship being updated on the right entity?
- Is the modified watchlist actually persisted?
- Do asynchronous database operations finish before the success response goes out?
- Does the transaction commit?
- Is entity-to-DTO mapping returning stale data?
- Are duplicate movies handled?
- Is a failure being masked as a success response?

The main bug is only the start. Candidates describe roughly 5–6 fixes in total, spread across:

- **Rate limiting**: identifying the right user or client, enforcing the configured request window, and returning `429 Too Many Requests` past the limit
- **Password rules**: the same min/max length constraints applied consistently across registration, password change, and related endpoints
- **Input validation, correct HTTP status codes, and error handling**

Multiple candidates also mention AI assistance inside this section, described as help understanding the code structure and hints while debugging. Reports differ on how prominent it is, so treat it as a possible aid rather than something you can rely on.

Notice what this section rewards: you build nothing from scratch. The app already runs. You need to understand an unfamiliar system quickly, locate where a real request breaks, and patch it without damaging neighboring behavior.

## How much does the debug section count?

There's no official answer, and Amazon has not published how it combines the three parts. What exists is a pile of self-reported outcomes from community threads, and they point somewhere useful:

- **15/15 DSA + 1/6 debug** (Spring Boot): still advanced
- **12/15 + 1/6**: team matching email 7 days after flagging the DSA issue to the recruiter
- **11/15 + 6/6** (Django, SDE1 India): passed the OA, notified about two months after the test
- **15/15 + 6/6** (Spring Boot): an information-request email a week later, then silence for two more weeks
- **14/15 + 6/6**: 15+ days with no reply
- **0/15 + 6/6**, **7/15 + 5/6** (2028 intern batch), **15/15 + 4/6**: scattered outcomes with mixed results

Two community observations, both from individuals and neither official: one commenter guessed the debug round is still in beta and may carry less weight; another noted the Spring section gets rough if you haven't waded through dependency injection and autoconfiguration quirks, while a strong DSA score "carries the day." The data supports a cautious version of that: DSA looks like the dominant variable, but nobody with a 6/6 debug score in these threads reports being rejected outright, and the 1/6 cases had 12–15/15 DSA to lean on.

Response timing is all over the place: from about 8 hours (one candidate's rejection looked automated) to several weeks, with one passing notice arriving two months after the assessment.

## Spring Boot, Django, or Node?

All three frameworks have produced 6/6 debug scores in candidate reports, so the language matters less than comfort. Two cautions from real experiences:

- A candidate was told he could use Go, then found only Django and C++ available at the start. He panicked, failed the debug section, and got what looked like an automated rejection roughly 8 hours later. Confirm your language options with your recruiter before the test, in writing.
- Spring Boot adds a layer of annotations, dependency injection, and autoconfiguration behavior that trips people who know Java but not Spring. If your Spring experience is thin, either budget serious prep time or honestly consider the Django or Node route.

## A 2–4 week prep plan

Split your time roughly by the OA's structure.

**Weeks 1–2: DSA patterns.** Since the coding question demands modeling plus a known technique (sorting + greedy, BFS, graph traversal), drilling patterns beats grinding random problems. This is where a structured course earns its keep: AlgoMonster organizes its material around roughly 48 reusable templates, a flowchart for mapping an unfamiliar problem to the right pattern, and 300 curated problems built to teach those patterns. 👉 [See AlgoMonster Pro's full content and current plans](https://algo.monster/subscribe?fpr=li69)

**Weeks 2–3: codebase debugging.** Clone any small Spring Boot project and practice the exact moves the MovieDB task demands. Set a breakpoint at the hand-off between a controller and its service, launch the app in debug mode from your IDE's Spring Boot dashboard, and step through one real request with Step Into, Step Over, and Step Out. Watch the Variables panel: in one widely used tutorial, an entity's `id` reads `null` until the repository assigns it during save, exactly the kind of invisible detail that separates "reading what should happen" from "seeing what did happen." Then work through the checklist themes: does the save persist, does the transaction commit, does the DTO return stale data, does every failure path actually return a failure?

**Week 3: backend behaviors.** Implement rate limiting once (per-user identification, request window, 429 response), enforce a password policy across multiple endpoints, and make sure you know which HTTP status codes belong to which failure.

**Week 4: logistics.** Confirm your framework options with the recruiter, and practice explaining your reasoning out loud, since some reports suggest AI assistance is available in the debug section and knowing how to use hints efficiently is its own skill.

## AlgoMonster plans and pricing

AlgoMonster's official pages currently show three tiers. Prices on its own site have moved (a third-party review from October 2026 notes the yearly plan listed at $119 in one AlgoMonster blog post and $99 on the pricing page, with a March 2026 breakdown putting Lifetime as high as $459), so treat the table below as the day's numbers.

| Plan | Price | Billing | What you get | Best for | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | Sample lessons to test the teaching style | Deciding if the text-and-template format clicks for you | [Open the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro Yearly | $99/year on the current pricing page | Annual, auto-renews, no monthly option | Full Pro content: Foundation course, ~48 templates, 300 curated problems, pattern Flowchart, Speedrun drills, Low-Level Design, AI coding interview practice, Discord | One focused hiring cycle | [View Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $378 list; currently $189, plus code **LEARNPATTERNS** for another 10% at checkout | One-time, includes free updates | Everything in Yearly, permanently | Multiple hiring cycles or long-horizon prep | [See the lifetime offer](https://algo.monster/special-offer?fpr=li69) |

Three things to know before paying, all from AlgoMonster's own pages or a detailed October 2026 third-party review:

- **No monthly plan exists.** Paid access starts at a full year up front.
- **Cancellation stops the next billing period but doesn't refund a charge already taken**, per user reports on AlgoMonster's own forum. The Terms and Conditions page showed no published refund section when checked in October 2026; one user did get a refund by emailing support@algo.monster, another reported no reply. If you buy Yearly, set a renewal reminder.
- **Not everything is bundled.** Partner courses such as Quant SWE Interview Prep are sold separately.

One learner testimonial on AlgoMonster's site credits the platform with helping them land a role at Amazon Alexa. It's a marketing quote from the company's own page, so weigh it accordingly, but it does show the pattern-first approach has worked for at least one Amazon-bound candidate.

Also worth stating plainly: AlgoMonster covers the DSA half of this OA well and the debug half only indirectly (its plan list includes AI coding interview practice). The MovieDB-style debugging is best trained on real codebases with a debugger, as outlined above.

## FAQ

**Can I use breakpoints inside the HackerRank OA?** Unknown. Candidates have asked this publicly without a definitive answer. Assume print-based debugging is the safe baseline, and practice reading code with your eyes as well as with a debugger.

**Do I need deep Spring Boot framework knowledge (annotations, configuration)?** No official answer exists here either. But the inspection checklist leans on transactions, persistence, entity mapping, and DI behavior, so basic Spring literacy clearly helps. One candidate's question on this exact point went unanswered in the community too.

**How long until I hear back?** Anywhere from 8 hours (one rejection appeared automated) to 8+ weeks. One candidate who finished May 11 got the passing email July 16. Silence for two weeks means nothing yet.

## Where to go from here

If your DSA is already solid at the Medium-Hard level with custom modeling, spend most of your remaining time on codebase debugging drills. If Spring Boot is unfamiliar, decide early: either commit two weeks to DI, autoconfiguration, and the persistence layer, or plan to pick Django or Node at the assessment start. And before anything else, email your recruiter to confirm which languages will actually be offered, because the one documented prep disaster in these threads came from a promised language that wasn't there.

For the pattern-drilling half, 👉 [start with AlgoMonster's free lessons](https://algo.monster/subscribe?fpr=li69) and upgrade only if the format works for you; if you decide it does, the lifetime plan at $189 with LEARNPATTERNS is the version that survives more than one hiring cycle.
