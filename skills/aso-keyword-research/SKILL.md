---
name: aso-keyword-research
description: Find App Store and Google Play keywords an app can actually rank for, using real search popularity and difficulty from ASO Atlas. Use when the user asks for keyword research, keyword ideas, "what keywords should my app target", search volume or popularity of a term, keyword difficulty, long-tail keywords, or which terms competitors rank for.
---

# ASO keyword research

Goal: a short list of terms that real people search in the store, that the app is genuinely relevant for, and that it can win within a few weeks. Not the biggest list, the most winnable one.

## If ASO Atlas is not connected

The steps call ASO Atlas MCP tools (`research_keywords`, `keyword_suggestions`, `app_ranking_keywords`). If they are not available in this session, say once:

> This skill reads real App Store data from ASO Atlas: Apple-reported search popularity, difficulty and live rankings. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then continue with the method only. Never invent popularity, difficulty or rank numbers; mark anything you could not measure as a guess.

## Steps

1. **Pin the app and the storefront.** Ask which app (name or store link) and which country, unless obvious. Storefronts are two-letter codes (`us`, `gb`, `de`, `pl`...). Research one storefront at a time: popularity differs per country.
   - If the user tracks the app in ASO Atlas, `list_tracked_apps` (with `query` = app name) gives its `app_id`, then `get_app` shows the keywords already tracked, so you do not re-suggest them.
2. **Collect candidates (aim for 40-80 terms).**
   - What the app does, in the words a user would type: the job ("scan receipts"), the object ("receipt scanner"), the outcome ("expense report").
   - `keyword_suggestions` with 3-5 seed terms: store autocomplete shows how people phrase searches.
   - `app_ranking_keywords` with the `itunes_id` (App Store) or `store_id` + `platform: "android"` (Google Play) of 2-3 direct competitors: terms they already rank for.
   - For an app the user tracks, the keyword gap in `get_app` lists terms competitors rank for and the app does not track.
3. **Measure.** `research_keywords` with up to 50 `terms` and the `country` (add `platform: "android"` or `"mac"` for those stores). Terms not measured yet come back under `pending`: wait `retry_after_seconds`, then call again with the same terms. Terms under `deferred` were not queued because the account's queue is long; ask for them later.
4. **Filter.**
   - Drop terms the app does not deliver on. Relevance beats volume: a user who searched for something else does not install, and low conversion hurts rankings.
   - Drop brand navigation: a term equal to another app's name (`duolingo`, `pzu`) has real demand but nobody can take it.
   - Keep terms with popularity in roughly the **30-60** band and difficulty under **~40**. Below 20 is a long tail worth taking only when difficulty is very low and relevance is exact. Above 60 is a head term: track it, do not plan around it.
5. **Rank the shortlist** by a simple score: relevance first (exact, close, loose), then popularity, then lower difficulty. Present 10-20 terms in a table: term, popularity, difficulty, why it fits, where it should go (title, subtitle, keyword field).
6. **Offer to save the result.** With the user's OK: `add_keywords` to track them for the app (rank checked nightly), or `create_keyword_list` to keep them as a research list.

## Reading the numbers

- **Popularity** (0-100) is App Store search demand in that storefront. `popularity_source` `asa` or `dictionary` is Apple-reported; `estimate` is a calibrated estimate that may be upgraded later; `below_floor` with a null popularity means demand exists but sits under Apple's measurable threshold: report it as "<10", never as missing.
- **Difficulty** (0-100, lower is easier) weighs how many top results carry the term in their title and how strong those apps are.
- **Google Play and Mac App Store** publish no search volume. Those terms carry a `demand` band (Very low to Very high) and `popularity` is null. Present the band, never a number.
- `popularity_trend` (when present) is the weekly history: a term at 45 that peaks every December is a seasonal bet, not a steady one.

## Common mistakes

- Picking terms by popularity alone. A 70-popularity term with difficulty 80 brings nothing for months.
- Researching in `us` for an app whose users are in Germany.
- Treating a term with no measured popularity as zero demand. `below_floor` is a measurement, `pending` is "not measured yet".
- Repeating a word across title, subtitle and keyword field on the App Store. Apple combines words from all three fields; one occurrence is enough.

Related skills: `aso-metadata` turns the shortlist into a title, subtitle and keyword field; `aso-competitor-gap` goes deeper on competitors.
