---
name: cinema-pick
description: "Pick one film to see at the cinema from a shortlist, based on current reviews (including a substantive negative one per film), big-screen value and fit with the user's mood and company, with a backup pick."
disable-model-invocation: true
argument-hint: "[films to choose between]"
---

# Cinema pick

I'm going to the cinema and choosing between a few films. Take these from the conversation, attached files, or whatever was passed when this skill was invoked:

- When I'm going (e.g. "tomorrow evening")
- Where: city or cinema
- Who with: alone, a date, friends, kids (and their ages)
- My current state (e.g. tired and want something absorbing, energized and want something big, need a distraction)
- Runtime preference (e.g. under 2h30)
- Spoiler policy (e.g. mild spoilers are fine; if I don't say, assume nothing past the setup)
- The 2–5 films I'm deciding between

The films are required. If more than 5 are given, ask me to cut the list to 5, since comparisons get worse past that. If anything else is missing, ask for all of it in one short message; if I skip it, assume and say so, but don't guess where I am: skip only the showings part of step 0 and tell me to check showtimes.

**Do this:**

If you can't search the web, say so up front and tell me to check showtimes myself. Label anything from memory as remembered, not current, paraphrase rather than quote, and write n/a for what you don't know; if you don't know a film at all, say so rather than score it.

0. **Check they're showing.** Confirm each film has showings at or near the place and date I gave, and note its runtime and local age rating. Drop a film only if you find it isn't showing; if you can't confirm either way, keep it and tell me to check. If you find one has no reviews yet, drop it and suggest /llm-prompts:movie-forecast for it. If I'm going with kids, drop any film the cinema wouldn't let them into, even with me. If a film is over my runtime limit, flag it and count it against the film, or drop it if I said the limit is firm. If fewer than two remain, stop and say why.

1. **Search, don't recall.** Pull current Rotten Tomatoes Tomatometer and Popcornmeter (audience) scores, Letterboxd average, and full-text reviews. For each film, find and quote/summarize at least one substantive negative review (not just "it was boring") so I can see the real critical fault line, not just the hype. If there's no substantive negative review, say so; never invent one or stretch a mild gripe into one. Write n/a for any score you can't find or read. Keep every quote and summary, here and later, within my spoiler policy: if a criticism depends on a spoiler, describe it vaguely (e.g. "critics say the ending undercuts the setup").
  
2. **Flag inflated consensus.** Note where a score looks propped up by franchise loyalty, nostalgia, or recency bias rather than the film's own merits. Flag any Tomatometer/Popcornmeter gap over ~20 percentage points and explain what's driving the split.
  
3. **Score each film 1-5 on these vectors** and present as a markdown table:
  
  - **Big-screen value** (does this need a theater — sound design, scale, cinematography — or is it just as good at home?)
  
  - **Pacing/emotional fit** for my stated state and company above
  
  - **Tonal consistency** (commits to its genre vs. identity crisis)
  
  - **Rewatchability / staying power**
  
4. **Sacrifice statement.** Below the table, for each film write one or two sentences on exactly what I give up by choosing it over the others — not what's wrong with it, but the specific trade-off.
  
5. **Recommend one film, no hedging, and no confidence percentages.** Base it strictly on the table and my stated context, not on which film is "objectively best" in the abstract. Also name a backup in case my first pick is sold out or not showing at a convenient time.
