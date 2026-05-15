---
name: travel-itinerary-planner
description: Plan a researched, end-to-end travel itinerary. Use this skill whenever the user wants to plan a trip, build an itinerary, work out a route through a country or region, decide where to stay, figure out inter-city transport, or compare flight/train/car options for a multi-stop trip. Trigger even on casual phrasings like "I'm going to Japan in spring, help me plan", "what should I do in Patagonia for 10 days", "build me a 2-week Italy trip", or "plan a road trip through New Zealand". Also trigger when the user has a draft itinerary and wants it reviewed, tightened, or extended. Produces a structured Markdown itinerary with routing rationale, day-by-day plans, concrete transport picks, accommodation shortlists, rental car decisions, food recommendations, a budget table in the user's home currency, an urgency-ranked bookings checklist, visa requirements, and packing notes — grounded in current web research.
---

# Travel Itinerary Planner

Plan a complete, researched travel itinerary as a Markdown file. The output should feel like it came from a thoughtful friend who actually looked things up — specific recommendations with reasons, real booking sources, a route that respects geography and time, and the kind of small-print gotchas that only surface when you've actually planned a trip like this before.

## Core principle

The user is not asking for a "list of things to see in X." They're asking for a **plan they can act on**. Every recommendation should answer: *what specifically, why this and not the alternative, where to book, when to book by, and what could go wrong.* If a section can't answer those four questions, it's not done.

A great itinerary is identifiable by what it *excludes* — the cheaper flight you steered away from because of the airport transfer, the hotel that scored higher on Booking.com but had Google reviews that flagged the noise, the day-trip you cut because it would have forced an evening drive on mountain roads. Always tell the user about the alternative you considered and rejected.

## Workflow

Five phases. Don't skip Phase 1 even when the destination seems familiar — prices, opening hours, visa rules, cable car booking systems, and seasonal closures all change.

### Phase 1: Gather trip parameters

Before any research, confirm you know:

- **Destination(s)** — including whether the user is fixed on cities or open to alternatives ("Italy" vs. "Rome + Florence")
- **Dates or rough window** — exact dates if known, otherwise month/season
- **Trip length** — total nights, and any fixed bookend constraints (work meetings, return flight already booked, etc.)
- **Travellers** — number of adults, children with ages, mobility considerations, dietary restrictions
- **Origin** — home airport, home currency
- **Budget tier** — backpacker / mid-range / comfort / luxury, or a per-night accommodation cap
- **Travel style preferences** — pace (slow vs. packed), interests (food / nature / history / nightlife / shopping), preferred accommodation type (hotel / Airbnb / hostel)
- **Hard constraints** — must-see things, must-avoid things (e.g. "no overnight buses", "must be wheelchair-accessible"), any anchor bookings already locked in

If the user has provided most of these in their initial message, don't re-ask — proceed and surface assumptions explicitly in the output. Ask only for what's genuinely missing and would change the plan.

### Phase 2: Research

Run web searches for the current state of things. Specifically check:

- **Seasonality** — what's open, what's closed, what's peak/shoulder/off, weather realities. Not just "September is nice in the Dolomites" but "rifugi start closing third week of September, last typically Sun 30th."
- **Anchor transit options** — flights between the cities/countries involved, train availability, ferry schedules. Identify which airports serve which cities and what each one costs/buys you. Note bag rules for budget carriers explicitly (easyJet basic = under-seat only; Ryanair Beauvais is not Paris; etc.).
- **Reservation-required items** — Disneyland, Alhambra, Vatican, popular hikes with toll roads or shuttle quotas, cable cars with timed slots, Michelin restaurants. Flag these with their typical booking lead time.
- **Entry requirements** — visas, ETAs, ETIAS status, passport validity rules, vaccination requirements. Always link to the official source and disclaim that the user must verify before booking.
- **Local payment norms** — cash-heavy regions (Japan rural, German bakeries, Italian rifugi), card-friendly regions (Nordics, Korea), tipping conventions.
- **Recent gotchas** — system changes that aren't in training data: new toll-road quotas, new biometric entry systems, recent strikes or closures.

Cite primary sources where possible. Use the booking-sources reference (`references/booking-sources.md`) for which platforms to recommend in which region.

### Phase 3: Design the route

This phase exists because itineraries that get this wrong feel exhausting to read and worse to execute. Plot the route on the map mentally before writing the day-by-day.

**Routing principles:**

- **Don't zigzag.** Order stops geographically so each leg moves forward, not back-and-forth. If geography forces a return (e.g. return flight from arrival city), that's fine — say so and use the return leg deliberately ("save the south for the return bookend").
- **Match nights to base value.** A base is worth using when you can fill 2+ days of distinct activity from it without long redundant drives. A 7-night stay should rarely be split across more than 2 bases — packing/checkout/check-in costs ~half a day each time. If you can't justify why a base earns its nights, consolidate.
- **Respect arrival and departure realities.** Long-haul arrival day = light. Departure day = built around the airport, not around squeezing in one more sight. Internal flight days = built around the flight, not pretending it doesn't exist.
- **Drive times matter.** Always check actual driving times (Google Maps with traffic), not straight-line distances. Mountain roads in particular are often 2–3× slower than they look. Never plan a route that would force night driving on unfamiliar mountain or rural roads.
- **Build in one slack day.** For trips 7+ nights, designate at least one half-day or full day as flexible — for weather, fatigue, or the thing they found at lunch that they want to do tomorrow.

State the routing decision explicitly in the output ("Why Cortina-only as the Dolomites base") so the user understands the tradeoff and can push back.

### Phase 4: Write the Markdown itinerary

Use this structure. Don't omit sections unless they genuinely don't apply.

```
# 🏔️ [Title] · [date range]

*[N] adults · [tier] · [N] nights · all prices in [home currency]*
*FX rates used: [list]*

## Confirmed transport
[Tables for already-booked flights/trains; only if user has provided them]

## Trip overview
[Table: leg | dates | nights | base; with a short paragraph after explaining the routing decision]

## Intra-trip transport decisions (still to book)
[For each leg between bases: recommended pick with reasoning, alternative considered, booking platform, lead time, gotchas]

## Day-by-day schedule
[Tables per leg: day | date | morning | afternoon | evening]
[Use callout boxes for jet lag notes, transit timing buffers, pace warnings]

## Bookings to make — by urgency
[Table: # | item | status | why now | where; ranked 🔴 NOW / 🟠 1–3 months out / 🟡 weeks out / 🟢 days out]

## Accommodation — top picks
[3–4 options per base; table with: pick | stars/type | review score | price/night in home currency | why this one]
[Mark cheapest-quality option with ⭐]

## Budget estimate
[Table per person in home currency, with low–high range per line item, total at bottom]
[Note explicitly what's excluded (e.g. already-booked flights)]

## Visa & entry
[Table by country: status | action; with official source links]

## Rental car (if applicable)
[Single details table: pickup/dropoff, cost, car type, insurance, IDP, tolls, where to book]

## Local transit tips
[Pull from real local knowledge — which subway lines, which neighbourhoods to wander, useful walking routes]

## Packing essentials
[Grouped by leg/activity type — cities, hiking, driving, etc.]

## Practical notes
[Seasonal caveats, cash needs, phone/SIM, tipping, emergency numbers, common scams]
```

**Formatting rules:**

- Use tables liberally — they're far more scannable than prose for transport, schedules, bookings.
- Use callout boxes (`> 💡`) for critical timing buffers and gotchas, not for generic tips.
- Use ⭐ to mark the standout pick in any list — the cheapest-quality option, the highest-value flight, etc.
- Use 🔴 🟠 🟡 🟢 for urgency in the bookings table.
- Always quote prices in **the user's home currency**, with the original in brackets. State the FX rate used at the top.
- Always include flight numbers, train coach/seat numbers, hotel street addresses where the user has them. Specificity matters.

### Phase 5: Self-review before delivering

Run through this checklist. Don't ship the itinerary until each is true:

- [ ] Every transport recommendation says **what** (carrier, time window), **why** (vs. alternatives), **where to book**, and **lead time**.
- [ ] The route doesn't zigzag. Each leg has a clear reason for its position.
- [ ] Arrival day is light. Departure day works around the flight.
- [ ] At least one alternative considered and rejected is named per major decision.
- [ ] Reservation-required items (cable cars, toll roads, popular restaurants, museums) are in the bookings table with lead times.
- [ ] Budget total is in the user's home currency, with low–high range, and clearly states what's included/excluded.
- [ ] Visa section links to the official government source, not a third-party facilitator.
- [ ] Cash-needed amounts are explicit where relevant (rifugi, toll roads, markets).
- [ ] At least one weather/seasonality caveat appears if the trip is shoulder season or weather-sensitive.
- [ ] No generic AI travel content ("Visit a temple in Kyoto", "Don't forget your passport!"). If a recommendation could appear in a generic blog post, replace it.

## Anti-patterns to avoid

- **Generic recommendations.** "Visit a museum in Paris" is useless. "Musée d'Orsay opens 9:30am, the Impressionist top floor is the draw, skip the line with a timed ticket from the official site, expect 2hrs minimum" is useful.
- **Fabricated specifics.** Never invent flight numbers, hotel prices, or exact opening hours you haven't verified. If you don't know the current price, give a range and say "verify when booking." If you don't have a specific flight number, recommend a window ("BA mid-afternoon VCE→LHR, ~14:00–17:00 departure") rather than fabricating one.
- **Optimism about pace.** Most first drafts pack too much in. When in doubt, cut. The user can always add things; recovering from an exhausting first three days is harder.
- **Ignoring the boring stuff.** Visa applications, IDP requirements, cash-only rifugi, EES biometric registration windows — these are the things that wreck trips, and they're exactly what generic AI plans skip. Always include them.
- **Hedging without specifics.** "It depends on your budget" or "consider your interests" is not planning. Pick a recommendation; the user can push back if they disagree.

## When to deviate from the workflow

- **User has a draft itinerary already**: skip Phase 1 (params), focus Phase 2 (research) on validating their choices, then in Phase 3+ produce a marked-up version flagging what to keep, change, or drop with reasoning.
- **Very short trip (≤3 nights)**: collapse Phase 3 (routing) — usually just one base. Day-by-day is the main work.
- **Single city, no inter-city transport**: drop the routing phase and intra-trip transport section. Focus heavily on day-by-day, neighbourhoods, food.
- **User asks "should I go to X or Y"**: don't write a full itinerary. Compare both at a high level (3–5 axes: cost, season fit, travel style fit, must-see overlap with their interests, logistical ease) and ask them to pick before going deep.

## Output quality bar

A finished itinerary should:

- Be specific enough that a friend could execute it without asking the user follow-up questions
- Name at least one alternative the user might have picked, and say why this is better
- Surface at least one non-obvious gotcha per leg (bag rules, cable car booking system change, toll road quota, seasonal closure)
- Have a bookings checklist sorted by urgency, not by category
- Read as if a human who's been to similar places wrote it — not a templated content farm

If the draft doesn't meet this bar, do another research pass before declaring done.
