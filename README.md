# vacation-planner

A Claude Code workspace for planning family vacations end-to-end — from hotel research to Notion publishing — using a single slash command.

## What It Does

Type `/plan-vacation Mallorca 7` in Claude Code and the skill will:

1. Read your family's profiles from `info/` for personalized recommendations
2. Ask for travel dates and any special requests
3. Research family-friendly hotels and car rental options via web search
4. Research activities, beaches, and dining
5. Draft a structured plan in `planning/`
6. Publish a formatted page to Notion

## Prerequisites

- [Claude Code](https://claude.ai/code)
- A Notion account with the Notion MCP connected (`claude mcp add notion`)

## Setup

**1. Clone**

```bash
git clone https://github.com/YOUR_USERNAME/vacation-planner.git
cd vacation-planner
```

**2. Fill in your profiles**

Edit `info/family.md` with your shared preferences (home base, hotel style, budget, etc.), then fill in the individual traveler files in `info/`. Rename or duplicate files as needed for your group size.

**3. Connect Notion**

```bash
claude mcp add notion
```

Follow the prompts to authorize your Notion workspace.

**4. Plan your first vacation**

Open the project in Claude Code and type:

```
/plan-vacation Mallorca 7
```

## Keeping Personal Data Private

Your real traveler profiles are private — use a local `personal` branch that is never pushed to GitHub:

```bash
git checkout -b personal
git add info/
git commit -m "Add personal profiles"
# never: git push origin personal
```

To pull in template improvements from main:

```bash
git checkout personal
git merge main
```

See `CLAUDE.md` for the full branch strategy.

## Customizing

- **Traveler profiles** — rename/add files in `info/` freely; the skill reads all of them
- **Secondary language** — add a `Secondary Language` field to `info/family.md` to get a translated copy of your plan appended to the Notion page
- **Skill workflow** — edit `.claude/skills/plan-vacation/SKILL.md` to change research criteria, Notion structure, or anything else

## License

MIT — see [LICENSE](LICENSE)
