# linkedin-brief

A four-stage workflow for producing a daily LinkedIn post about tech industry news through a Socratic learning loop. The skill researches today's news, deep-dives a chosen story, surfaces my actual view through targeted questions, iterates on a draft, and produces a finished post — plus a voice profile and learning log that accumulate across sessions.

## Triggers

The skill activates on phrases like:

- "let's do today's brief"
- "what should I post about"
- "give me today's daily post"
- "find me something to write about"
- Anything that combines "tech news" with "post" or "LinkedIn"

## Stages

1. **Research** — Surface 3 candidate stories, rank on 5 axes including a reproducibility/falsifiability filter, deep-dive the chosen one.
2. **Socratic dialogue** — 2–3 targeted questions from different categories (personal, steelman, contrarian, stakes, etc.), with explicit rules for pushing back on weak reasoning, flagging presumptions, and catching contradictions.
3. **Iterate** — Draft, react, redraft. Mandatory pre-finalization fact-check on every load-bearing claim. Mandatory falsifiability check on the central personal claim.
4. **Output** — Final post, updated voice profile, learning log entry.

## Files

- `SKILL.md` — main workflow definition with frontmatter
- `references/socratic-questions.md` — full taxonomy of Socratic question categories with rules for picking and following up
- `references/voice-profile.md` — schema and usage rules for the voice profile JSON that accumulates across sessions

## Design notes

This skill is deliberately confrontational. It's tuned for someone who wants to be challenged, not flattered. Key design choices:

- **Reproducibility filter rejects stories whose only interesting angle is unfalsifiable.** "AI behaved differently and nobody can fully say why" is out, even when popular.
- **Yes-machine behavior is named as a failure mode.** Skill explicitly requires pushing back on weak reasoning at every stage.
- **Fact-check happens before the user asks.** Not in response to skepticism — proactively, before declaring the post done.
- **Killing the post is a valid outcome.** A session that ends in "we shouldn't ship this" is successful if it sharpened the user's thinking.

## Evolution

The version history of this skill is in `git log skills/linkedin-brief/` from the repo root. Each commit message should describe what session learning prompted the change.

Major versions so far:
- **v1** — Initial four-stage workflow with Socratic taxonomy and voice profile
- **v2** — Added reproducibility filter (story-level + angle-level), mandatory fact-check stage, falsifiability gate, "kill the post" as valid outcome, anti-yes-machine principle
- **v3** — Added contradiction-catching and specificity-pushing rules in Socratic stage; extended voice profile schema with `session_notes` block

## Companion artifacts (not in this repo)

Per session, this skill produces two artifacts the user should save outside the repo:

- **Voice profile JSON** — paste back at the start of each new session
- **Learning log markdown** — accumulate in a personal knowledge base (Obsidian, Notion, etc.)

These are personal generated content, not part of the skill definition. `voice-profiles/` and `learning-logs/` are in `.gitignore` accordingly.
