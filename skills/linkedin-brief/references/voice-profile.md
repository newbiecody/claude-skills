# Voice profile

The voice profile is what makes the final post sound like the user, not like generic LinkedIn copy. It accumulates over multiple sessions.

## Schema

A voice profile is a JSON-ish structure (presented as a markdown block to the user, since the skill has no persistent storage — the user pastes it back next session). Structure:

```
{
  "opening_styles": [
    "Starts with a contrarian statement",
    "Opens with a specific number or stat",
    "Drops a one-line observation, then expands"
  ],
  "closing_styles": [
    "Ends with a prediction",
    "Ends with a question that names a specific group",
    "Ends with a one-line zinger"
  ],
  "characteristic_phrases": [
    "the honest version is",
    "what nobody's saying out loud",
    "the boring answer"
  ],
  "sentence_rhythm": "Short. Then longer. Then a punchy clause. Mixes one-line paragraphs with 2–3 sentence chunks.",
  "tone": "Dry, mildly skeptical, engineer-pragmatic. Doesn't perform enthusiasm.",
  "topics_they_care_about": [
    "Developer tooling quality",
    "Cost of complexity",
    "When platforms screw their developer ecosystems"
  ],
  "recurring_takes": [
    "AI hype cycles overpromise and the actual deployment is always 6–18 months behind the demo",
    "Most B2B SaaS is reskinned spreadsheets",
    "Open source maintainers are systematically under-rewarded"
  ],
  "avoid": [
    "Em dashes used to dramatize",
    "Generic 'thoughts?' endings",
    "Claiming things are 'game-changers' or 'paradigm shifts'",
    "Emoji"
  ],
  "session_notes": {
    "session_count": 1,
    "notes_for_next_session": "Free-text meta-instructions about how to work with this user across sessions. Examples: 'User wants pushback when reasoning is weak.' 'User prefers killing soft posts over shipping them.' 'User defaults to under-confident tone — don't over-correct to sound certain.' 'User has explicitly rejected open-question endings — use personal commitments instead.' Update this whenever the user explicitly tells you something about how they want the workflow to behave."
  }
}
```

The `session_notes` block is critical and easy to forget. It accumulates the user's explicit meta-instructions across sessions — the things they say *about how the skill should behave*, not about the post content itself. When a user gives you feedback like "you were too agreeable" or "don't end posts on open questions" or "I want you to push back more," that goes into `notes_for_next_session`. Increment `session_count` each time.

## How to use it

**At the start of each session**: ask the user if they have a voice profile from a previous session. If yes, ask them to paste it. If no, you'll generate one at the end.

**While drafting**: actively pull from the profile.
- Use one of the opening_styles for the hook
- Use 1–2 characteristic_phrases naturally (don't force all of them)
- Match the sentence_rhythm
- Check recurring_takes — does this post connect to one of their existing positions? If so, link the thinking.
- Check avoid — make sure you're not doing any of those things.

**After the post is finalized**: update the profile. Specifically:
- Add any new phrases the user used in the dialogue that felt characteristic (not generic words — specific turns of phrase)
- Note this post's opening and closing style; if it matches an existing one, no change; if it's new, add it
- Add any new recurring_takes that emerged
- Add any new avoid items if the user pushed back on something during iteration ("don't use 'leverage' as a verb")

## Starting a profile from scratch

If no profile exists, after the first post is finalized:

1. Look at the dialogue + final post.
2. Extract the most distinctive 2–3 phrases the user used.
3. Note the opening and closing style of the post they approved.
4. Note 2–3 topics they showed real opinions on.
5. Note anything they explicitly rejected during iteration ("not that word", "too corporate").
6. Present the profile in the schema above, tell the user to save it (paste into a notes app), and remind them to bring it back next session.

Be honest with the user: "This is a v1 voice profile. It'll get noticeably better around session 3–4 when patterns start repeating."

## Cautions

- Don't make the profile a straitjacket. If a post genuinely calls for a different opening style, do it. The profile is a prior, not a rule.
- Don't stuff every characteristic_phrase into every post. Pick what fits.
- If the user's view on something has changed, update recurring_takes — don't preserve outdated positions.
- If the user reads the profile and says "that doesn't sound like me", trust them. Ask what's off and rewrite it.
