---
title: "Overbuilt Into a Noise Machine"
date: 2026-12-04
description: "AI made building nearly free, so the skill that matters now is taking things out. Knowing when takes remembering how fast the simple version ran."
tags: ["ai", "systems", "operations", "scaling", "principles"]
ShowToc: false
ShowReadingTime: true
draft: false
---

On December 4 I looked at what my AI agents and I had built at Grafe and said it out loud: we had overbuilt into a noise machine.

The machine was supposed to make me more efficient. Instead we gated it, meaning every change had to pass checks before it counted, and then we overgated, to such high standards that it did the opposite. It was full of guardrails that made me slow and frustrated. Our auction marketing launch had grown to about 50,000 lines of code across 106 scripts, and one launch needed eight preview runs before it would go. We had 222,000 lines of tests guarding 253,000 lines of code. In five days, 174 of 288 attempts to save a backup copy of the work were refused because a test failed, and one check alone caused 93 of those. When we read every measurement we had, only one type of ad showed proof it was worth the money. Our last 18 targeted search ads had spent $204 for 24 clicks and zero bids.

None of it came from one bad decision. Every time something broke, we added a rule or a test so it couldn't break that way again, and each one made sense the day we added it. Twelve days before the cut, I had asked for every repeated mistake to be made impossible in code.

I got to the point where I wanted to rip it out and start over with a fresh rebuild. I didn't, because there were parts that were good, and because I could remember the super fast, smooth days. As I bolted more and more on, and added more and more one-off tests, I could watch the efficiency drop. I'd lived in the simple version, so I could feel the slide, and that's how I knew that if I got back to the minimum viable product, I'd be rolling again.

With AI a rebuild is cheap, which is the trap. A fresh build with the same habits would have grown right back into the same thing. Taking things out was the harder move, and so far it's working.

When I teach this to other business leaders, the room usually runs from people who use AI all day to people just getting started. Most of them don't have smooth days to remember yet, so I don't teach them my stack. I teach three rules:

1. Ask the MVP question: "What's the minimal viable product in its simplest form that accomplishes our goals?" Ask it before you build, and again before you add anything.
2. Follow the noise rule. If a check, alert or gate fires and nobody acts on it, it's noise. Cut it.
3. Don't create solutions for problems that don't exist. AI will happily solve them, and sometimes the answer is pen and paper.

There's a fine line between the right amount of friction and too much. Too much, and you [scare off the users](/thoughts/users-do-the-scaling/). I'm the builder, so I got frustrated and cut. Someone on your team won't complain. They'll quietly go back to doing it the old way, and users are where the next tool comes from. Our task manager started as mine, then one of my partners asked for it, and now the whole team runs on it.

So keep it so simple my mom can use it. I love my mom, and she's in her mid-70s.

I'm still working out a few things. Will the cuts hold, or will something we deleted come back to bite us? Is a written rule enough to keep the noise from growing back, when a pile of written rules is how we got here? And how does someone who never had the fast days notice the slide? My best guess is to write down on day one how long the task takes, so you have something to come back to.

Related: [Guardrails After](/essays/guardrails-after/), [The Agentic Shift](/concepts/the-agentic-shift/), [Teaching What You're Still Learning](/thoughts/teaching-what-youre-still-learning/), [Working at the Edge](/concepts/working-at-the-edge/), [The Discipline of Enough](/essays/the-discipline-of-enough/), [The Stewardship of Human Attention](/essays/the-stewardship-of-human-attention/)
