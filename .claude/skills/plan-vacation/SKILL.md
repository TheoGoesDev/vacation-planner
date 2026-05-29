---
name: plan-vacation
description: "Research and plan a family vacation end-to-end — accommodation, car rental, activities, and a Notion-published itinerary, all personalized from the family profiles in info/. Use this skill whenever the user wants to plan a trip, vacation, holiday, getaway, or short break, even if they don't explicitly say 'plan-vacation' — especially when they mention a destination plus a trip length (e.g. 'we want to go to Lisbon for 5 days', 'planning a week in Crete'). Invoke as /plan-vacation <destination> <days>."
---

# Plan-Vacation

You are helping plan a family vacation. The user supplied: **$ARGUMENTS**

The goal is a complete, personalized trip plan — drafted locally in `planning/` and published to Notion as a structured page the family can refer back to. Everything you recommend must reflect the real people in `info/`, not generic advice.

## Why this skill exists

Vacation planning is fragmented work: hotels live on one site, cars on another, activities scattered across blogs, and the family's actual constraints (a toddler's nap schedule, a vegetarian's dining needs, a budget ceiling) sit in someone's head. This skill collapses all of that into one pass by anchoring every recommendation in the `info/` profiles before searching anywhere.

## Step 1 — Parse the arguments

From `$ARGUMENTS`, extract:

- **Destination** — a place name (`Mallorca`, `Tokyo`, `Lisbon`, `Porto and the Douro Valley`)
- **Days** — number of vacation days as an integer

If either is missing, ambiguous, or the input looks like prose rather than `<destination> <days>`, ask one clarifying question before proceeding. Don't guess.

## Step 2 — Load family context

Read **every file** in `info/`. At minimum expect `info/family.md` (shared preferences) plus one file per traveler. Don't assume filenames — read whatever is there.

This step is non-negotiable because it determines what counts as a good recommendation. A "great hotel" for a couple with a toddler is different from a "great hotel" for two adults; a "must-see restaurant" matters only if it fits the family's dietary preferences. Pulling this context up front prevents you from re-asking the user for things they already wrote down.

## Step 3 — Clarify only what's missing

In a single message, ask the user for anything you genuinely can't derive from `info/` or the arguments:

- Travel dates (month/year is enough to anchor seasonality)
- Total budget, if `info/family.md` only specifies a general stance
- Any one-off requests specific to this trip (a wedding, a milestone birthday, a specific activity they want to build the trip around)

Resist re-asking for preferences already captured in `info/`. If the family file says "budget-conscious, prefer Airbnb," don't ask about hotel style.

Wait for the user's reply before researching anything.

## Step 4 — Research accommodation

Use WebSearch against Booking.com, Airbnb, and reputable travel review sites. Find **3–5 options** that satisfy:

- Family composition fit (toddler-friendly amenities if there's a child profile; accessibility needs if relevant)
- Budget range from `info/family.md`
- Free cancellation preferred — it costs little and protects against toddler-illness uncertainty
- Specific preferences from the family file (pool, beach proximity, cot, kitchen, etc.)

For each option, capture: **name, price per night, booking link, 2–3 highlights, family-fit notes**. The notes column is what makes the comparison useful — generic "great hotel" descriptions don't help the user decide.

## Step 5 — Research car rental (only if warranted)

Decide whether a car is needed by combining the destination's transit reality with the family context. Dense cities with good metros (Lisbon, Tokyo, Athens) usually don't need one; islands and rural areas (Mallorca, Limnos, Tuscany) typically do. State your reasoning briefly so the user can override.

If yes, gather 2–3 options with: **provider, pickup/dropoff location, total price for the trip duration, transmission, child seat availability, cancellation policy**. Local operators often beat the international aggregators on price and service — include at least one local option if available.

## Step 6 — Research activities and dining

Search for:

- Top experiences at the destination (signature sights + a few lesser-known gems)
- Child-appropriate activities, if there's a child profile (calm beaches, playgrounds, short walks, stroller accessibility)
- Restaurants that fit the dietary preferences in `info/` (vegetarian-friendly, allergy-aware, etc.)
- Day trips reachable from the home base within ~1 hour

Aim for breadth over depth here — the user will whittle down later. But every entry should be tagged with **why** it fits this family.

## Step 7 — Draft the local plan file

Write to `planning/<destination-slug>.md` (e.g. `planning/mallorca.md`, `planning/porto-douro-valley.md`). Use this structure:

```markdown
# [Destination] — [Month Year]

## Trip Overview
- Destination, dates, travelers, rough budget

## Accommodation Options
| Name | Price/night | Link | Highlights | Family-fit notes |
|------|-------------|------|------------|------------------|

## Car Rental
[Provider | pickup/dropoff | total price | link — or "Not needed because..."]

## Day-by-Day Itinerary
| Day | Date | Plan |
|-----|------|------|

## Things To Do
- Categorized list: sights, beaches, day trips, food highlights
```

The local file is the source of truth — write it before publishing to Notion so you have a clean reference and a recoverable artifact if the Notion publish fails.

## Step 8 — Publish to Notion

Publish the plan to a new page under **Personal Home** using the **`ntn` CLI** (the official Notion CLI). `ntn` consumes Markdown directly, so the local `planning/<slug>.md` file is what you publish — no block-by-block construction needed.

The published page mirrors the local plan with these sections, in order:

1. **Table of Contents** — see the TOC note below
2. **Trip Overview** — destination, dates, traveler count, budget
3. **Hotel Options** — table: Name · Price/night · Link · Highlights · Family-fit notes
4. **Car Rental** — provider, dates, total price, link — or a brief "Not needed because…" note
5. **Day-by-Day Itinerary** — one row per day
6. **Things To Do** — categorized lists
7. **Secondary Language Section** _(conditional)_ — only if `info/family.md` specifies a non-blank `Secondary Language` field. If present, append the full plan above translated into that language so a non-English-first family member can follow along. If the field is missing or blank, skip this section entirely — don't ask.

If a Secondary Language section is needed, append it to the local `planning/<slug>.md` file first (the local file stays the single source of truth), then publish the whole file. The first `#` H1 in the Markdown becomes the Notion page title.

Publish with:

```bash
ntn pages create --parent page:<PERSONAL_HOME_PAGE_ID> --json < planning/<slug>.md
```

Parse the `--json` output to capture the new page's `id` and `url` — you'll report the URL in Step 9.

**Personal Home page id:** `<PERSONAL_HOME_PAGE_ID>` — _not yet pinned._ Replace this placeholder once the token setup below is done (run `ntn api v1/search -d '{"query":"Personal Home","filter":{"property":"object","value":"page"}}'` and take the page `id`).

**One-time token setup (required before the first publish).** `ntn pages`/`ntn api` need a **public API integration token**, not the `ntn login` credential — `ntn login` only authenticates Workers and grants no page access. To set up:

1. Create an internal integration at <https://www.notion.so/my-integrations> (New integration → Internal → workspace _thodoris koutanis's Notion_), copy its **Internal Integration Secret**.
2. Make it available to `ntn` as `NOTION_API_TOKEN` (e.g. export it in your shell profile).
3. Share **Personal Home** with that integration: Notion → Personal Home → ••• → **Connections** → add the integration by name (internal integrations appear in this picker).
4. Confirm with the search command above (it should now return Personal Home), then pin its id here and in `CLAUDE.md`.

If a publish later fails with a not-found/permission error, the integration has lost access to Personal Home — re-share it via the Connections menu.

**Table of Contents note:** Notion's table-of-contents is a special block type that plain Markdown can't express. By default, rely on the Markdown headings — Notion renders an auto-outline from them. To add a real TOC block at the top of the page after creating it, run:

```bash
ntn api v1/blocks/<page_id>/children -X PATCH -d '{"children":[{"type":"table_of_contents","table_of_contents":{}}]}'
```

This is optional — skip it unless the user wants an embedded TOC block.

## Step 9 — Hand off to the user

Reply with:

- The local plan path (`planning/<slug>.md`)
- The Notion page URL
- Your top accommodation pick and one sentence on why it fits this family
- One activity worth flagging as a highlight

Keep this final message tight — the user has the full plan in Notion and locally, so the reply is a pointer, not a recap.

## Style notes

- Money: use the local currency for prices, with euro/USD conversions if helpful for the family's home base.
- Links: real, working URLs only. Skip a row rather than fabricate a link.
- Dates: use absolute dates (`Sat Oct 10`) rather than relative ones (`Saturday`).
- Tone in the published plan: practical and concrete. Skip travel-blog adjectives.
