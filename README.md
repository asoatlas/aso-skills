<p align="center"><img src=".claude-plugin/icon.png" width="96" alt="ASO Atlas"></p>

# ASO Skills

Agent skills for App Store and Google Play optimization, built on real store data. Each skill tells your AI assistant how an ASO specialist works a problem, and reads the numbers from [ASO Atlas](https://asoatlas.com): Apple-reported keyword popularity, difficulty, live rankings in 59 storefronts, competitors' ranking keywords and, when you connect them, your App Store Connect and Google Play Console data.

Works with Claude (Claude.ai, Claude Desktop, Claude Code), Codex, Cursor and any client that supports [Agent Skills](https://agentskills.io).

## Skills

| Skill | Use it for |
|---|---|
| [aso-keyword-research](skills/aso-keyword-research/SKILL.md) | Keywords the app can actually rank for: popularity, difficulty, relevance |
| [aso-metadata](skills/aso-metadata/SKILL.md) | Title, subtitle and the 100-character keyword field; Play title, short and full description |
| [aso-listing-audit](skills/aso-listing-audit/SKILL.md) | "Why is my app not ranking?" A prioritized fix list backed by numbers |
| [aso-competitor-gap](skills/aso-competitor-gap/SKILL.md) | Keywords competitors rank for that your app does not |
| [aso-weekly-review](skills/aso-weekly-review/SKILL.md) | What moved this week and what is worth doing |
| [aso-market-expansion](skills/aso-market-expansion/SKILL.md) | Which countries to localize for next, with local keywords |
| [google-play-aso](skills/google-play-aso/SKILL.md) | Google Play keywords, listing and Play Console search terms |
| [app-store-performance](skills/app-store-performance/SKILL.md) | Impressions, conversion, downloads and proceeds: where the funnel leaks |
| [onboarding-funnel](skills/onboarding-funnel/SKILL.md) | Onboarding to paywall to purchase, retention, version and A/B comparisons |
| [prelaunch-aso](skills/prelaunch-aso/SKILL.md) | Name, keywords, tracking and analytics before release |

## Install

### 1. Connect ASO Atlas (the data source)

- **Claude.ai / Claude Desktop:** [add ASO Atlas from the Claude connector directory](https://claude.ai/directory/aso-atlas)
- **ChatGPT:** [open ASO Atlas in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acfae72f790819188c13c078f5c0323)
- **Claude Code:** `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`
- **Codex, Cursor, VS Code and others:** see [asoatlas.com/docs/connect-your-ai](https://asoatlas.com/docs/connect-your-ai)

You sign in with your ASO Atlas account on first use. ASO Atlas is a paid tool; without it the skills still explain the method, but they will not invent numbers.

### 2. Add the skills

**Any agent (Claude Code, Codex, Cursor and more), with the [skills CLI](https://skills.sh):**

```bash
npx skills add asoatlas/aso-skills
```

**Claude Code plugin** (skills, plus the ASO Atlas server if you want it):

```
/plugin marketplace add asoatlas/aso-skills
/plugin install app-store-optimization@asoatlas-skills
/plugin install aso-atlas@asoatlas-skills
```

**Claude.ai / Claude Desktop:** download a skill's `.zip` from the [latest release](https://github.com/asoatlas/aso-skills/releases/latest), then upload it in Claude's Skills settings.

## Try it

- "Find keywords my app can rank for in Germany. It's a habit tracker."
- "Audit my app's listing and tell me the three things to fix first."
- "Which keywords does Calm rank for that my meditation app doesn't?"
- "Rewrite my subtitle and keyword field for the US store."
- "How did my apps do this week?"
- "Where do new users drop off before the paywall?"

## How the numbers work

- **Popularity** (0-100) is App Store search demand in one storefront, Apple-reported where available. A term under Apple's measurable threshold shows as "<10".
- **Difficulty** (0-100) weighs how many top results carry the term in their title and how strong those apps are.
- **Google Play and the Mac App Store** publish no search volume, so those keywords carry a demand band (Very low to Very high), never a number.

## License

MIT. Skills are plain Markdown: fork them, adapt them to your workflow, send a pull request if something is wrong.
