---
title: "The Agentic Shift"
date: 2026-04-05
description: "Agents now do the work inside rules people write. The human's job narrows to setting standards, reading disagreements, holding the gates and taking things out."
tags: ['ai', 'technology', 'scaling', 'auctions', 'operations', 'marketing']
ShowToc: true
TocOpen: false
ShowReadingTime: true
draft: false
lastmod: 2026-12-05
---

## Definition

The agentic shift is measured by what the human stops doing. A February thought card borrowed that test from Stripe, and everything since applies it to Grafe's own work.

> "The jump from Level 3 to Level 4 is the real trust cliff." – [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/)

> "Quality becomes a property of the system, not the operator." – [We Automated Our Entire Marketing Stack With a Single Skill](/essays/we-automated-our-entire-marketing-stack-with-a-single-skill/)

> "Not long ago, a project like this meant hiring a data team. Now the agents handle the plumbing, and my part is picking which questions to ask." – [When the AIs Disagree, I Pay Attention](/essays/when-the-ais-disagree-i-pay-attention/)

> "AI made building nearly free, so the skill that matters now is taking things out." – [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/)

> "Lesson: ... review rounds checked the code against the spec, and nobody checked the output against the books." – decision notes on our nightly finance check

In the spring the shift was about one workflow. The marketing essay took the blank page out of 290 campaigns a year and cut my part to about 60 seconds of steering and approval per campaign. By October the scale had changed. I run a crew of agents across many windows, put more than 2 billion tokens through Claude most weeks, and have stopped reading most of what they produce. I read what fails, where models from different companies disagree, and anything that goes out under my name. The human didn't leave the loop. The job moved up a level, from doing the work to writing the standards the work is checked against.

The second part is what that does to build versus buy. When agents do the plumbing, a project that used to need a hire or a vendor becomes something one person can direct. The clearest test was a data warehouse. In August an outside firm proposed a 60-day first phase to stand it up and plan buyer-prediction models. By October we were building it in-house. Our developer built the warehouse and my agents did much of the plumbing. The in-house cost came to a fraction of the outside quote. The pattern kept going. By December we had offboarded two vendors, replaced the old reporting section of our website admin with a company dashboard built on our own data, and decided to run our own buyer survey, so each score sits next to that buyer's purchases.

The third part is what changes in the auction business itself. Proxy bidding already puts some buyers at Level 4: they set a ceiling and the system bids. The [findability essay](/essays/ai-cant-find-your-auctions/) argued that agents now do much of the discovery too, so a firm whose catalog a machine can't read loses its best buyers first. And the end state I keep describing in vendor meetings is agent to agent: the catalog posts, a model names the likely bidders from our own bid history, another writes the copy, a human approves, and the campaigns go out.

November widened delegation. December counted the cost. On November 20 a "chief" session, one lead agent that splits a job into pieces and hands each to a narrowly briefed helper agent, ran a whole auction launch, with me giving one go at the start and every outbound send read cold by a model from a different company. A finance check started reading the books at 5:10 every weekday morning. Meanwhile every burn kept turning into a rule, and on November 22 I asked for every repeated mistake to be made impossible in code. Twelve days later I judged the whole thing overbuilt. The campaign launch had grown to about 50,000 lines of code across 106 scripts. The tests were nearly as big as the code they guarded. In five days, 174 of 288 hourly backups were refused by checks that protected nothing live. I cut it back to the minimum that meets the goal and kept the checks on money, emails to people, customer data and anything that changes a live system. The guardrails-after habit from October is still how rules get written. December added the other half: a rule that fires and nobody acts on is noise, and cutting it is part of the job.

## Evolution

| Date | Source | Articulation |
|------|--------|-------------|
| 260224 | [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/) | Stripe's five levels, each defined by what the human stops doing. The trust cliff sits between Level 3 (help me decide) and Level 4 (decide for me). Auctions already run Level 4 tools: "Proxy bidding, max-bid systems, auto-bid, these are delegation tools." |
| 260412 | [We Automated Our Entire Marketing Stack With a Single Skill](/essays/we-automated-our-entire-marketing-stack-with-a-single-skill/) | Faced with "hire a marketing person or build a system," I built a single skill for 290 campaigns a year. The human keeps the steering check and final approval; every correction improves every future run. |
| 260624 | [If an AI Can't Find Your Auctions, Neither Can the Buyers](/essays/ai-cant-find-your-auctions/) | Agents are "fetching" rather than browsing, and tooling that once took real money and years "can now be stood up by one sharp operator with AI for a fraction of last year's cost." |
| 260728 | A conversation with an industry peer | The cost of having built. Our own platform cost far more than budgeted and carries a permanent monthly maintenance bill. My warning: "it works until scale." |
| 260804 | Discovery call with an outside data firm | The vendor version of the end state: catalog posts, AI proofs it, one "generate marketing" action runs audience selection and copy, a human gate, then deployment. Machine learning names the people, language models help write. |
| 260807 | Pitch for an off-the-shelf AI operating system | I didn't buy or pilot it. We had already built something similar in-house and were in a simplification phase. |
| 260825 | The outside firm's proposal call | A 60-day first phase was priced. I demoed our catalog skill rewriting 85 descriptions for an 87-lot sale in about 26 seconds and stated the aim: "two agents talking, not a pretty UI." |
| 260915 | Build-versus-buy research | Build versus buy split by layer. We can plausibly own first-party prediction; outside identities, intent feeds and the right to advertise to them stay licensed. Building with AI doesn't remove the duties that come with that data. |
| 260916 | Call with a peer comparing agent setups | An agent used my logged-in website session to pull invoice data on its own, which I found useful and unsettling. Agents get no credit card. |
| 261020 | [When the AIs Disagree, I Pay Attention](/essays/when-the-ais-disagree-i-pay-attention/) | The AI goes from a colleague I correct to a firm I run. Review by a model from another company replaces reading everything. |
| 261021 | Decision notes on the in-house build | After we declined the outside proposal, the build got a written pass/fail test: the warehouse loads clean five nights in a row, a pilot result by year end, one review at the end of February. |
| 261028 | [Guardrails After](/essays/guardrails-after/) | Projects nobody could staff exist because agents did the work; the guardrails get written after each burn. |
| 261120 | Decision notes on the chief session | Starting the chief is my go for the whole task. Sends go out on that go plus a cold read by Codex. A helper agent's report never counts as my approval. |
| 261121 | Decision notes on the company dashboard | An old report section replaced by an eight-tile company dashboard on our own nightly data. |
| 261122 | Notes on the repeat-mistakes program | The guardrail habit at its peak: make every repeated mistake "impossible in code," architecture first, then types, lints and tests. |
| 261125 | Decision notes on the nightly finance check | Agents check the books nightly and suggest fixes; staff post the routine ones; Claude posts only on my OK for each batch. The first real email was wrong where it mattered, because review checked code against the plan and nobody checked output against the books. |
| 261202 | Planning call for a January AI session | "The question has changed": no longer whether AI can do it, but what to have it do. |
| 261204 | Decision notes on the campaign and test cuts | Only Meta event ads showed measured value; targeted Search spent $204 for 24 clicks and no bids. The test suite shrank by more than 80% and a full run went from six minutes to under one. |
| 261204 | [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/) | "With AI a rebuild is cheap, which is the trap." The skill now is taking things out, and the noise rule: if a check fires and nobody acts on it, cut it. |
| 261205 | Decision notes on our buyer survey | Build over buy again, for the data: our own buyer survey, so scores sit next to sales. |

## Source Voices

- **Stripe** – The five-level framework and its test, what the human stops doing at each level (from [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/))
- **Matthew Prince** – Cloudflare's June 2026 number showing bots, crawlers and AI agents passing human web traffic, which the [findability essay](/essays/ai-cant-find-your-auctions/) builds on
- **An industry peer** – Asked how hard it was to build our stack, which drew out the honest numbers
- **An outside data firm** – The outside-team version of the build, which gave us a priced alternative to measure our own build against. Their point that an agent interface is a smaller build than a mature human UI backed the agent-to-agent aim
- **A founder pitching an AI operating system** – Likely the right product for most companies. We'd already built our own version
- **A peer running his own prospecting agent** – The call compared portable skills, model choice, and what agents may and may not touch
- **Our developer** – Builds the nightly data export that the in-house warehouse, the company dashboard and the new buyer survey all depend on
- **Another auction company** – The same build-versus-buy question somewhere else. Someone inside had already built much of what was being quoted
- **Our accounting staff** – They post the routine fixes the nightly finance check suggests, which keeps posting to the books in human hands

## Applications

- **[We Automated Our Entire Marketing Stack With a Single Skill](/essays/we-automated-our-entire-marketing-stack-with-a-single-skill/)** – The first full workflow handed to the system. A campaign takes 10 to 15 minutes, my part about 60 seconds, and "campaign 290 is as good as campaign 1."
- **The outside firm's proposal call** – I screen-shared the same morning's run on an 87-lot bakery-equipment sale: catalog descriptions, campaign copy, keywords and photo picks, with campaigns placed before the call. "LLMs do inference; Python does the work so token burn stays low."
- **[When the AIs Disagree, I Pay Attention](/essays/when-the-ais-disagree-i-pay-attention/)** – Review across companies on a real job. After a fix passed 757 automated tests and a replay of 15 past nights, Codex was asked to break it and found six real bugs in two rounds.
- **[Guardrails After](/essays/guardrails-after/)** – The search dashboard asks the major AI assistants the questions buyers and sellers ask and sends our marketing lead an agenda every two weeks, for tens of dollars a month in AI calls, replacing work we used to pay an agency for.
- **The chief session** – A full auction launch run by the chief on November 20. Ads went live on Meta and Google and 381 emails went out. A cold read by Codex caught a misread that every checker and I had passed: a brewhouse with eight fermenters had been read as one lot. Helper agents can't fire an irreversible step, and the chief re-reads my own logged words before each one.
- **The agent map** – Mapping our 72 skills showed where work gets lost between tools: the same rule kept in two places, and a usage log that silently counted 27 working skills as never used. Two merges and a list of skills to retire followed the same day.
- **The nightly finance check** – It reads the books at 5:10 AM and emails me. It never writes to the books on its own. After seven rounds of code review it shipped, and the first real email still flagged money moves that weren't owed. It was paused, rebuilt test-first, and given a new standard: readable in two minutes, every money move checked by hand.
- **The company dashboard** – Eight tiles from our own data replaced an old report section that had stopped working. Eleven of twelve recent sales matched our marketing reports to the cent.
- **The test and backup cut** – The check blocked our backup copy, never the change itself, because our scripts run straight from a shared folder. It came out, tests now run only where they catch something, and one daily full run alerts me on a failure.
- **The campaign cut** – A read of every measurement on file found value only in Meta event ads. Targeted Google Search and two other ad types were cut along with the code that ran them, and the remaining split test runs to 16 sales before anything else is locked.
- **The cleanup after** – The day after, about 98,000 net lines of code and configuration came out across 611 files.

## Tensions

- **Human out of the loop vs. the gates I keep.** The stated aim is "two agents talking," yet everything that touches money or Grafe's name adds a gate. The December cut settled where the gates stay: money, emails to people, customer data and live systems. Everywhere else, checks came out. Sources: the chief session, [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/).
- **Guardrails after vs. the noise machine.** October's answer to risk was to write a rule after every burn. By December that habit had built a pile of rules, each sensible the day it was added, that blocked more than it protected. The open question is whether a written rule can keep the noise from growing back, "when a pile of written rules is how we got here." Sources: [Guardrails After](/essays/guardrails-after/) vs. [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/).
- **Cheap to build vs. expensive to own.** The [findability essay](/essays/ai-cant-find-your-auctions/) says one operator with AI can stand up what used to take years. I gave a peer the other half: our platform ran far over budget and its maintenance "is a permanent monthly bill." Our own agent-built stack sent its bill in a different form: lines of code, refused backups and alerts nobody reads.
- **Review against the plan vs. output against reality.** A cold read by Codex catches bugs a builder can't imagine, and the chief's cold read caught a lot everyone else misread. But the finance check passed seven review rounds and was still wrong on the first real morning, because every round compared the code to the plan. Somebody has to read the output against the books. Sources: [When the AIs Disagree, I Pay Attention](/essays/when-the-ais-disagree-i-pay-attention/) vs. the nightly finance check.
- **What the build costs depends on who's counting.** Our pass/fail test for the build counts what we paid for it and leaves my hours out. The invoice also can't show whether the warehouse work pushed other work aside.
- **Owning the data vs. owning the upkeep.** The dashboard and the new survey both exist to put our data in one place, and both depend on one nightly export from our developer. A broken export costs a day of stale figures on a staff page, but the same break also stops the category emails and marketing reports that night.
- **Build what's yours, buy what software can't make.** Outside identities, intent feeds and the right to advertise to them can't be coded around.
- **Theater vs. efficiency.** If agents bid against agents, the competition and emotion that make auctions work fall away, leaving price discovery without the room. Source: [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/).

## What's Open

1. What does trust look like at Level 4? Delegation needs a different order of trust than recommendation. (from [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/))
2. Is there a Level 6 where the agent sells on your behalf too: listing, pricing, negotiating, the full cycle? For an auction company that is the seller side of the business. (from [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/))
3. Does the in-house build pass its test? The pilot result is due by year end and the review at the end of February.
4. Which outside data, if any, is worth buying once we own the prediction layer?
5. What never got built because the tool wasn't on an approved list? (from [Guardrails After](/essays/guardrails-after/))
6. "Will the cuts hold? Something we deleted on 12/4 may come back to bite us." (from [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/))
7. "Is a written rule enough to keep the noise from growing back, when a pile of written rules is how we got here?" (from [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/))
8. "Does that line carry to a business that isn't an auction company?" The line: checks stay on money, emails to people, customer data and live systems. (from [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/))
9. If agents are the buyers doing discovery and our agents are doing the marketing, when do the two sides meet directly, a buyer's agent querying our catalog with no ad in between?
10. With the human's job reduced to standards, disagreements, gates and cuts, what happens to the judgment that used to come from doing the work by hand? I knew when to cut only because I remembered how fast the simple version ran. Someone who starts with agents has no such memory.
11. On jobs I no longer read, who checks the output against reality? The finance check got a hand-checked standard after it failed. Most of what the agents produce has only the review of code against plan.
12. We keep replacing vendors with builds of our own, and each build adds upkeep and leans on the same nightly export. At what point does the stack of owned tools become the thing that needs simplifying, the way the campaign launch did?

Related: [Five Levels of Agentic Commerce](/thoughts/five-levels-of-agentic-commerce/) · [We Automated Our Entire Marketing Stack With a Single Skill](/essays/we-automated-our-entire-marketing-stack-with-a-single-skill/) · [If an AI Can't Find Your Auctions, Neither Can the Buyers](/essays/ai-cant-find-your-auctions/) · [When the AIs Disagree, I Pay Attention](/essays/when-the-ais-disagree-i-pay-attention/) · [Guardrails After](/essays/guardrails-after/) · [Overbuilt Into a Noise Machine](/thoughts/overbuilt-into-a-noise-machine/) · [True Market Value: Why Structured Data Is the Last Moat in Auctions](/essays/true-market-value-last-moat/) · [Acquiring Capability vs. Hiring Headcount](/thoughts/acquiring-capability-vs-hiring-headcount/) · [Cognitive Defense Against Default Drift](/thoughts/cognitive-defense-against-default-drift/) · [Digital Exhaust](/thoughts/digital-exhaust/) · [Memory Half-Life](/thoughts/memory-half-life/) · [Same Mind, Same Blind Spots](/thoughts/same-mind-same-blind-spots/) · [Structure Reveals Strategy](/thoughts/structure-reveals-strategy/) · [Systemic Rivals Against Default Drift](/thoughts/systemic-rivals-against-default-drift/) · [The Movie That Matches the Outcome](/thoughts/the-movie-that-matches-the-outcome/) · [The Yin and Yang of Governance](/thoughts/the-yin-and-yang-of-governance/) · [Users Do the Scaling](/thoughts/users-do-the-scaling/) · [Working at the Edge](/concepts/working-at-the-edge/)
