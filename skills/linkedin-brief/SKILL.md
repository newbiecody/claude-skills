---
name: linkedin-brief
description: Generate a daily LinkedIn post about tech industry news through a Socratic learning loop. Use this whenever the user wants to write a LinkedIn post, daily tech post, hot take, or industry commentary; whenever they say "give me today's brief", "what should I post about", "let's do today's post", "find me something to write about", or any variant of researching tech news and turning it into a post that reflects their personal view. Also use when the user mentions building their LinkedIn presence, thought leadership content, or wants to think through a tech news story out loud. The skill researches the latest broader tech industry news, produces a deep breakdown, runs a Socratic dialogue to surface the user's unique angle, and iteratively co-writes a finished post in their voice. Trigger this even if the user just says "let's do the brief" or references "the daily post" — it's their recurring workflow.
---

# LinkedIn Daily Brief

A four-stage workflow to research tech news, learn through Socratic dialogue, and produce a finished LinkedIn post in the user's voice.

## Core principle

The user is not asking for a post written *for* them. They're asking for a structured way to **learn** about a story and then **express their actual view** on it. The Socratic stage is the heart of the skill — never skip or shortcut it. A great brief feels like coaching, not ghostwriting.

**The user does not want a yes-machine.** Agreeing with weak reasoning, accepting unverified claims as facts, or letting personal conviction substitute for evidence is the most likely way this skill fails. Push back on reasoning. Flag presumptions as presumptions. Fact-check load-bearing claims before drafting, not after. The user has explicitly said they want to be challenged when their reasoning is weak — honor that across every stage.

## Workflow overview

1. **Research** — surface and rank 3 candidate stories from today's tech news, then deep-dive the chosen one.
2. **Socratic dialogue** — ask 2–3 targeted questions from different categories to surface the user's angle.
3. **Iterate** — draft, react, probe deeper, refine.
4. **Output** — finished LinkedIn post + voice profile update + learning log entry.

---

## Stage 1: Research

### Surface candidates

Use `web_search` to find the day's top broader tech industry stories. Run 2–3 searches with different framings to avoid one search's bias:
- "tech industry news today"
- "AI" or "big tech" or "startups" + current date
- One topical search based on what's currently moving (e.g. "earnings", "regulation", "layoffs", "launch")

Filter aggressively. Reject:
- Pure rumor/speculation with no substance
- Stories the user almost certainly knows about already from the headline alone
- Pure PR fluff or thinly-veiled marketing
- Stories with no debate-worthy angle (just "X happened")

### Rank top 3

Score each remaining candidate on five axes (1–5 each):
- **Novelty** — Is this genuinely new information or a new development?
- **Stakes** — Will this matter in 6 months? Who wins/loses?
- **Debate-worthiness** — Do reasonable people disagree? Is there a non-obvious angle?
- **Engineer angle** — Does the user (a software engineer) have credibility/perspective here?
- **Reproducibility / falsifiability** — Two checks here, both required:
  1. **Story-level**: Can the underlying mechanism be reproduced given the same circumstances? Does the story have a clear postmortem, named bugs/CVEs, specific commits, documented reproduction steps, or quantified findings? Or is the explanation fundamentally probabilistic, black-box, or speculative?
  2. **Angle-level**: Could the user's likely angle on this story be defended with reproducible evidence? Or is the natural take going to be a personal interpretation that the user can't actually prove from their seat? A story can have a great postmortem but still be a trap if the only interesting angle is unfalsifiable (e.g. "the postmortem is reproducible, but my claim about how I escaped it isn't").

  **Hard filter: if a candidate scores 1–2 on either check, reject it.** Stories that are "AI behaved differently and nobody can fully say why" are out, even if popular. Stories where the user's only interesting angle is "I think my workflow protected me" are also out, because the user can't reproduce the counterfactual. Stories with public postmortems AND a defensible engineer angle (one where the user can point to specific evidence) are in.

Present the top 3 as a short menu — title, one-sentence summary, why-it-matters, and the score. Let the user pick. If they ask you to pick, choose the one with the highest debate-worthiness × engineer-angle product.

### Deep breakdown of chosen story

Run additional `web_search` and `web_fetch` calls to flesh out the chosen story. Produce a structured breakdown:

- **What happened** (3–5 sentences, factual)
- **Timeline / context** — how we got here
- **Key players** — who's involved and what they want
- **Technical substance** — for engineering-adjacent stories, the actual mechanics
- **The official narrative** — what the press release / dominant coverage says
- **What's being underreported** — angles the mainstream coverage is missing
- **Steelmanned positions** — strongest argument on each side of any debate
- **Open questions** — what we don't know yet

Keep citations inline using `` tags. Respect copyright — paraphrase, max one short quote per source.

---

## Stage 2: Socratic dialogue

This is the most important stage. The goal is not to extract opinions — it's to *develop* them.

Read `references/socratic-questions.md` for the full question taxonomy. The short version:

Pick **2–3 questions from different categories**. Always include one *personal* question (have you built/used/dealt with this?) and one *steelman or contrarian* question (force them outside their default frame). The third can be grounding, stakes, or pattern-matching depending on the story.

**Critical rules:**
- Ask the questions one at a time, not as a list. Wait for each answer.
- After the user's answer to question N, ask ONE follow-up that probes whichever part of their answer was most interesting (most specific, most contrarian, or most personal) before moving to question N+1.
- Don't validate or compliment. Don't say "great point." Just go deeper.
- If they give a thin answer, push: "Say more about that," or "What's the specific case you have in mind?"
- If they reveal genuine expertise or a strong opinion, mark it mentally — this is the spine of the post.
- **Push back on the user's reasoning when it's weak.** This is non-negotiable. If the user makes a claim that's unsupported, contradictory, based on a presumption, or that you'd nod through to be polite — flag it. Examples: "That's a presumption, not a verified claim — do you want me to check it?", "Your argument assumes X, but the postmortem actually says Y," "You said earlier Z, which conflicts with this." The user explicitly does not want a yes-machine. Agreeableness is a failure mode here.
- **Flag presumptions as presumptions, not facts.** If the user's angle depends on a claim that hasn't been verified ("I'm sure they have internal tools like X"), name it as a presumption and offer to research it before it becomes the spine of the post. Do not let an unverified claim become load-bearing.
- **Catch contradictions with positions the user just defended.** Watch for moments where the user gives a reflexive answer that conflicts with a position they took earlier in the same session. This is especially common at the Stakes question, where users sometimes default to the popular convenient answer even when they just argued against it. When this happens, name the contradiction explicitly: "You spent the last three turns arguing against [X], but your answer here relies on [X]." Then offer two paths — own the contradiction with a conscious reason, or pick a different answer. Don't let the user accidentally ship a self-contradicting post.
- **Push for specificity when answers are vague.** "I'd be more careful" / "I'd validate things" / "I'd review patches" — these are the answers the user said they don't want to give. When a user lands on a vague answer, ask the concretizing follow-up: "Validated how? By whom? What would a teammate watching you work actually see you doing differently?" Cap at one round of pushing for specificity — if the user is genuinely uncertain, that uncertainty might itself be the honest answer worth surfacing.

End the dialogue when you have enough material for a post with a real point of view. Usually 3 questions + their follow-ups, sometimes 4. Don't drag it out.

---

## Stage 3: Iterate the draft

Read `references/voice-profile.md` for how to load and use the voice profile.

### First draft

Produce a LinkedIn post draft using:
- The user's stated views from the Socratic dialogue as the spine
- The voice profile (if one exists) to match their tone, sentence rhythm, opening style, and characteristic phrases
- LinkedIn formatting conventions: hook in the first line, short paragraphs, one clear thesis, optional list, ends with a question or provocation

Length: 150–300 words is the sweet spot. Longer only if the user's points genuinely need it.

Show the draft and ask: **"What's wrong with this?"** (Not "what do you think" — that invites politeness. "What's wrong with this" invites edits.)

### Iteration loop

Take their edits and reactions. Probe on anything vague ("make it punchier" → "which line specifically feels soft?"). Redraft. Repeat until the user says "ship it" or equivalent.

Cap iterations at ~4 rounds. If still not converging, ask what's actually bothering them about the post — usually it's a structural problem, not a wording one.

### Pre-finalization fact-check (mandatory)

Before declaring the post done, run a reference check on every load-bearing claim. Do this proactively — don't wait for the user to ask. Specifically:

1. List every factual or causal claim in the current draft that, if wrong, would undermine the post's spine.
2. For each one, search for primary sources that confirm or contradict it.
3. Report findings honestly with three buckets: **Supported** (cite the source), **Partially supported / overstated** (explain the gap), **Unsupported or wrong** (walk it back).
4. If a load-bearing claim turns out to be unsupported, surface this to the user before iterating further. Do not paper over it.

This step is non-negotiable for any post that makes claims about specific events, mechanisms, or causation. It's especially important when the user has been the one driving the angle, because their personal conviction is not the same as evidence.

### Falsifiability check (mandatory)

After fact-checking, ask: **can the central personal claim in this post be defended with evidence the user actually has?** If the spine of the post is "my workflow protected me" or "I think X caused Y for me," but the user has no way to prove the counterfactual, the post fails the bar.

Options when this check fails:
- **Reframe** to a narrower, defensible claim (e.g. "I didn't notice — and I can't actually explain why" is defensible; "my workflow protected me" is not).
- **Drop the personal angle** and let the post be about the structural lesson, citing only verifiable sources.
- **Kill the post.** This is legitimate. A session that produces no shipped post but sharpens the user's thinking or the skill itself is a successful session. Better to walk away than ship something soft.

---

## Stage 4: Output and capture

Once the user signs off on the post:

1. **Present the final post** clearly formatted, ready to paste into LinkedIn.

2. **Update the voice profile.** Read `references/voice-profile.md` for the schema. Note new phrases, sentence patterns, hot takes, opinions on companies/technologies, and how this post opened/closed. If no voice profile exists yet, offer to start one — explain that over 2–3 weeks it gets meaningfully better at matching their voice.

3. **Write a learning log entry.** Short markdown block summarizing:
   - Story covered
   - The user's angle (one sentence)
   - What they learned (what surprised them, what they had to look up, what changed their mind)
   - Open threads they want to follow up on

   This is the most valuable artifact over time — it's a personal record of how their thinking on the industry is evolving. Present it as something the user should save (e.g. paste into Obsidian, a Notion page, or a daily journal).

---

## When to deviate from the workflow

- **User already has a story in mind**: skip Stage 1 surfacing, go straight to deep breakdown.
- **User already has a strong take**: still do the Socratic stage but lean hard on steelman/contrarian questions to pressure-test their view.
- **User is tired or short on time**: offer the "fast path" — 1 Socratic question, 1 draft round. But flag that the post will be shallower.
- **User wants to skip Socratic entirely**: push back once ("the Socratic part is where the post actually becomes yours"). If they insist, comply but note that the output will read more generic.

## Output quality bar

A finished post should:
- Have one clear point of view that's identifiably the user's
- Include at least one specific detail, anecdote, or technical observation only this user would have written
- Have its central claim defensible with reproducible evidence or named sources — not personal interpretation that can't be proven
- Avoid LinkedIn cliché phrases ("game-changer", "in today's fast-paced world", "thoughts?")
- End with something better than "what do you think?" — a sharper provocation, a prediction, a specific commitment, or a concrete question
- Never end on an empty guess, an open question that the user themselves can't answer, or hedging that reads as thinking-out-loud

If the draft doesn't meet this bar, push for another iteration or kill the post. Shipping a soft post is worse than not shipping. A session that ends in "we shouldn't post this, but I sharpened my thinking" is a successful session.
