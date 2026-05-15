# travel-itinerary-planner

A five-phase workflow for producing a researched, end-to-end travel itinerary as a Markdown file. Drawn from real trip-planning patterns — specifically the Sep 2026 London → Paris → Dolomites → London trip.

## Triggers

The skill activates on phrases like:

- "plan me a trip to X"
- "build me a [duration] itinerary for X"
- "I'm going to X in [season], help me plan"
- "what should I do in X for [N] days"
- "plan a road trip through X"
- "review/tighten/extend this itinerary" (with a draft attached)

## Phases

1. **Gather trip parameters** — destinations, dates, length, travellers, origin, budget tier, style preferences, hard constraints
2. **Research** — seasonality, transit options, reservation-required items, entry requirements, payment norms, recent gotchas
3. **Design the route** — geography-first ordering, base-count optimization, drive-time reality checks, slack day
4. **Write the Markdown itinerary** — structured sections: overview, transport decisions, day-by-day, bookings checklist, accommodation, budget, visas, rental car, transit tips, packing, practical notes
5. **Self-review** — checklist before delivering

## Files

- `SKILL.md` — main workflow definition with frontmatter
- `references/booking-sources.md` — regional booking platforms (accommodation, flights, trains, buses, car rental, activities, restaurants, visa, insurance, currency); rules for when to recommend a rental car and when not to; 2026 entry-system notes (UK ETA, EES, ETIAS)

## Design notes

This skill is tuned to produce itineraries that feel **executable**, not aspirational. Key design choices:

- **Specificity over scope.** Every transport recommendation must include what, why, where to book, and lead time. Generic "visit a museum" content is explicitly called out as an anti-pattern.
- **Alternative-considered framing.** Every major decision names the alternative that was rejected and why. This is what separates a researched plan from a content-farm article.
- **Gotcha discipline.** The skill mandates surfacing at least one non-obvious gotcha per leg (bag rules, toll-road quotas, seasonal closures, cash-only zones). These are exactly what generic AI plans miss.
- **Home-currency budgeting.** All prices in the user's home currency with FX rates stated up front. Original-currency in brackets. Low–high ranges, not point estimates.
- **Urgency-ranked bookings.** 🔴 NOW / 🟠 1–3 months / 🟡 weeks / 🟢 days — sorted by when to act, not by category.
- **Built-in self-review.** Phase 5 is a checklist of quality gates that must pass before delivery. Includes "no generic AI travel content."

## Companion artifacts

The itinerary itself is the artifact. The user typically saves it to Notion, Google Docs, or a personal trip-planning document. The skill doesn't generate a persistent "voice profile" the way linkedin-brief does — each itinerary is mostly self-contained.

## Evolution

- **v1** (Apr 2026) — Initial workflow with morning/afternoon/evening day blocks and 5 always-include items
- **v2** (May 2026) — Rebuilt from scratch drawing on patterns from a real executed Europe trip plan. Added: explicit phase 5 self-review, alternative-considered framing, gotcha discipline as a quality bar, urgency-ranked bookings table, 2026 entry-system notes (UK ETA, EES, ETIAS), expanded budget carrier guidance, drive-time reality check rule
