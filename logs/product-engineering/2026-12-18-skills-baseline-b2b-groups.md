# Product Engineering: Skills baseline + two reachable B2B customer groups
- **Date:** 2026-12-18 (ledger W04-Fri; content was planned for W04-Thu, Dec 17)
- **Actual minutes:** 60 (his estimate)
- **Roadmap:** PE Week 1/24
- **Status:** done (both artifacts complete; English summary done, his own unassisted rewrite deferred to next warm-up)
- **His takeaway (said to himself):** "I will turn my workplace into a learning space."

## Covered
- Why a baseline: a check-up before a fitness program. No grading; a reference point to measure growth.
- The 6 roadmap capabilities, one at a time, in plain words with analogies (+ Taglish).
- What a reachable B2B customer group is, and why we name groups before any product (practice discovery on real people; capstone only after evidence).
- How today connects Week 1 theory (outputs/outcomes, four risks) to practice.
- Vanity vs actionable metrics; shadowing support calls as a low-cost way to hear customers; PREP (Point, Reason, Example, Point) for organizing thoughts.

## Artifact 1: Skills baseline (his ratings, 1–5)
Scale: 1 = haven't done it, 2 = once / with help, 3 = on my own a few times, 4 = regularly and it changes decisions, 5 = could teach it.

| # | Capability | Rating | Evidence | Gap he most wants to close |
|---|---|---|---|---|
| 1 | Product judgment + customer discovery | 2 | ISE UI redesign: his boss (stakeholder) flagged that dashboard numbers don't match and don't show dealers the full picture. He first showed users a mockup, saw they only reacted to the visuals, and switched on his own to asking how they use the current product. Found most trouble comes from account setup, not only the dashboard. Questions were worded with AI help; the idea and judgment were his. | Organizing his thoughts, in the questions he asks and in explaining what he learned |
| 2 | UX, interaction design, accessibility | 3 | Bloopo home screen: noticed people (starting with his wife) explore by scrolling images, not searching. Added a pull-up list under the map, sorted nearest to farthest, with item thumbnails grouped by store. | Cut tap depth (store → listing → item → details) to 1–2 taps; check flows with real users, not just one |
| 3 | Full-stack delivery + TDD | 3 (coach: evidence looks like 4; revisit) | Built and shipped Bloopo end-to-end with AI-assisted coding; tests on everything plus simulation tests that mimic users to find UX issues. Live on the iOS App Store. | Finish the Google Play release (needs more human testers); his target: next week |
| 4 | Analytics, experimentation, business | 2 | Bloopo admin map of users (has a store, recent activity, online now). Deliberate choice: grow the user base before monetizing. | Know which numbers he can act on (actionable vs vanity), e.g. buyer message → reservation |
| 5 | Security, correctness, reliability, ops | 1 | Correctness covered by tests/simulations. No logs, uptime checks or operational metrics on Bloopo yet. Knows the log → rule → alert → owner chain from Cyber (Nov 28). | Know when Bloopo is down or failing (start with an uptime check, then logs and alerts) |
| 6 | AI-native judgment, communication, leadership | 1 | Leads by example: reliable, on time, follows process, delivers. Builds with AI-assisted coding and reviews it. | Spearheading: proposing a direction, explaining the trade-off, getting the team to agree |

## Artifact 2: Two reachable B2B customer groups
First tried small eatery owners (uncle in the US, a tenant who manages an eatery, a friend in the PH) and Bloopo sellers. He then chose work, because he has daily access there and it fits inside existing time. Not a capstone choice.

| | Group 1: Support team (work) | Group 2: Auto dealers (the company's customers) |
|---|---|---|
| Who | Support agents who handle auto dealer complaints | Dealers whose inventory shows on their websites through the product |
| How to reach 3+ | Coworkers he sees daily; ask 3 for 15 min: "Walk me through the last data complaint you handled." | Read recent data-complaint tickets first (cheap), then ask support to let him quietly listen in on ~3 dealer calls ("maybe" — support owns the dealer relationship) |
| Problem guess | Support spends a lot of time working out *why* a car is missing or a price is wrong, because they can't easily see where the data broke, so explaining it to the dealer is slow and hard. | Dealers find out late, sometimes from a shopper, that a car is missing or a price is wrong on their site, and it costs them leads and trust. |

Teaching point accepted: tickets are good existing evidence, but they show the symptom, not how much it hurts, how they found out, or the dealers who never file.

## Habit check (riskiest assumption + cheapest test)
- Bloopo listing panel. Assumption: "most people come to explore by scrolling images" (evidence: mostly one person). His first idea: add click tracking. Feedback: valid for later (Skill 4), but the cheapest test is non-code: watch 3 people use the app quietly, or ask 5 users "walk me through the last time you opened Bloopo."
- The habit is forming (he named a test), but he still reaches for code first.

## Friday English practice
- Felt hard ("like being fed to the wolves"); he worries about organizing thoughts and English as a second language. Scaffolded one sentence at a time.
- His words: "This week in product engineering, I learned that not all tasks give value. Value comes from the usage of the outcome of that task. If that outcome does not give value to anybody, then it was a waste of time and effort." Example: "the dashboard redesign. It looks better, but nobody has used it yet. I spent some time making it look good, so it got delayed. I should have launched it this week, so people can use it already."
- Feedback: clear; a teammate would follow it. The issue is extra words, not unclear thinking. Trick: one idea per sentence, short words, point first. Taught PREP (balikbayan-box analogy).
- Model rewrite (his content, trimmed): "This week I learned that not all work creates value. Value only comes when people use what we build. For example, I redesigned our dashboard, but nobody uses it yet, because polishing it delayed the launch. Next time, I'll ship earlier and learn from real use."
- He noticed on his own: "With your light feedback, I could have said it simpler." He then used PREP naturally (with the point at the end) when explaining missed sessions.
- His own unassisted rewrite: not done; moved to next lesson's warm-up.

## What he can now explain
- Why a baseline matters, and his own honest ratings with evidence.
- What a reachable B2B customer group is, and why discovery needs real people before any product.
- The difference between a stakeholder (his boss) and users (support, dealers).
- Why tickets alone aren't enough evidence.

## Notes for the PE parent
- **Bloopo is live on the iOS App Store** (he said "I just released Bloopo"); Google Play pending testers. STATUS still says "launch not confirmed"; the Bloopo row wasn't touched by this lesson.
- Energy: he said he's "not giving enough time"; e.g. last Monday work ran late and he was too tired. Responded with no guilt. Worth looking at in the weekly review without adding hours.
- Clarity: he got confused once about the goal ("are we building a new app?") until the theory → practice bridge was shown as a table. Show the "why this lesson" link up front next time.

## Next
Next PE slot: warm-up = his own 3–5 sentence rewrite of this week's summary using PREP; then the one-page product engineering manifesto + Week 1 review.
