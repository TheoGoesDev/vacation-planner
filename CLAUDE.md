# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

Vacation planning workspace for Theo, Lito, and toddler Arjen. The user describes a rough trip idea + dates, Claude researches hotels and car rentals, then publishes a structured plan to Notion.

## Directory Structure

- `info/` — Family profiles and shared preferences. **Always read these before planning.**
  - `family.md` — Home base, background, hotel/car preferences, shared travel notes
  - `theo.md`, `lito.md`, `arjen.md` — Individual profiles
- `planning/` — Working files per trip (research, drafts, comparisons)

## Publishing to Notion

Vacation plan pages are published with the **`ntn` CLI** (the official Notion CLI) — not an MCP server. Everything goes under **Personal Home**, a shared folder, pinned as `page:<PERSONAL_HOME_PAGE_ID>`.

- `ntn` reads Markdown directly, so the local `planning/<slug>.md` file is published as-is: `ntn pages create --parent page:<PERSONAL_HOME_PAGE_ID> --json < planning/<slug>.md`.
- The first `#` H1 becomes the page title; parse the `--json` output for the new page `id`/`url`.
- **One-time setup (required before the first publish):** `ntn pages`/`ntn api` need a **public API integration token** — the `ntn login` credential only authenticates Workers and grants no page access. (1) Create an internal integration at <https://www.notion.so/my-integrations>, (2) expose its secret to `ntn` as `NOTION_API_TOKEN`, (3) share Personal Home with it via Notion → Personal Home → ••• → **Connections**, then (4) pin its real page id in place of `<PERSONAL_HOME_PAGE_ID>` here and in the plan-vacation skill. Full steps are in `.claude/skills/plan-vacation/SKILL.md` (Step 8).

## End-to-End Workflow

1. **Read** all `info/` files to load family context
2. **Clarify** destination, dates, and any special requests from the user
3. **Research hotels** on Booking.com via web search — filter for:
   - Toddler/family friendly
   - Budget-conscious pricing
   - Free cancellation preferred
4. **Research car rental** if destination warrants it (manual transmission fine)
5. **Draft the plan** as a working file in `planning/`
6. **Publish to Notion** via the `ntn` CLI (see "Publishing to Notion" above) with the following page structure:

### Notion Page Structure

Each vacation plan should be a Notion page containing:

- **Table of Contents** — linked to each section for easy navigation. 
- **Trip Overview** — destination, dates, number of travelers, rough budget
- **Hotel Options** — table with columns: Name, Price/night, Link, Highlights, Toddler-friendly notes
- **Car Rental** — provider, pickup/dropoff, dates, price, link
- **Day-by-Day Itinerary** — simple day breakdown with activities
- **Things To Do** — interesting places, experiences, and local highlights worth visiting
- **Greek translation** - Content above repeats in Greek for Lito's reference.
