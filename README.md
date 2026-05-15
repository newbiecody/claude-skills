# claude-skills

Personal collection of [Claude skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) — reusable workflows that extend Claude with structured, repeatable procedures.

## What's a skill?

A skill is a folder containing a `SKILL.md` (the workflow definition) and any supporting reference files. Claude loads them on demand when a user request matches the skill's trigger conditions, defined in the `description` field of the SKILL.md frontmatter.

Skills here are personal — tuned to my workflow, my voice, and my preferences. They're not necessarily generalizable, and that's the point.

## Repo layout

```
claude-skills/
├── README.md                    # this file
├── .gitignore
├── skills/                      # all skills live here
│   └── linkedin-brief/          # one folder per skill
│       ├── SKILL.md             # required — workflow + frontmatter
│       └── references/          # optional — loaded on demand
│           ├── socratic-questions.md
│           └── voice-profile.md
└── scripts/                     # optional — packaging, validation helpers
```

Each skill is self-contained. To add a new one: create `skills/<name>/SKILL.md`, add references as needed, commit.

## Current skills

| Skill | Purpose | Status |
|---|---|---|
| [linkedin-brief](skills/linkedin-brief/) | Daily LinkedIn post generator via Socratic dialogue on tech news | Active |

## Installing a skill in Claude

1. Package the skill folder into a `.skill` file (which is just a zip with a specific structure). See [Packaging](#packaging) below.
2. In Claude (web or desktop): **Settings → Capabilities → Skills → Upload**.
3. Drop the `.skill` file. Claude auto-loads it when triggering conditions match.

## Packaging

The Anthropic-published [skill-creator tool](https://github.com/anthropics/skills) includes a `package_skill.py` script. To package a skill from this repo:

```bash
# from the repo root
python /path/to/skill-creator/scripts/package_skill.py skills/linkedin-brief
```

This produces `linkedin-brief.skill` (a zip) ready to upload to Claude.

If you don't have the skill-creator tool locally, you can also package manually:

```bash
cd skills && zip -r ../linkedin-brief.skill linkedin-brief/
```

The structure inside the zip must be `<skill-name>/SKILL.md` at the top level.

## Iterating on a skill

The recommended loop:

1. Use the skill in a Claude conversation
2. Note what worked and what didn't
3. Edit the SKILL.md or reference files in this repo
4. Re-package
5. Re-upload (replaces the previous version in Claude)
6. Commit the changes here with a clear message about what was learned

Skills get sharper with use. The git history of each skill is the record of how that workflow evolved.

## Skill design principles (personal)

These are conventions I follow across my skills — not enforced by Claude, just things I've found work:

- **SKILL.md describes the workflow, not the implementation.** Step-by-step structure, not prose.
- **References are loaded on demand**, not always. Use them for content that's only needed inside specific stages (taxonomies, schemas, examples).
- **The description field is the trigger.** Be specific about what phrases and intents should activate it.
- **Push back is built in.** I don't want yes-machines — skills should include explicit rules for challenging weak reasoning and flagging unverified claims.
- **Falsifiability gates are real.** Any skill that produces a published artifact should require the central claim be defensible with evidence, not personal conviction.
- **Killing the output is a valid outcome.** A session that ends in "we shouldn't ship this" is a successful session if the user's thinking is sharper.

## License

Private repo — no license. All skills here are personal artifacts not intended for public reuse.
