---
name: google-play-aso
description: Google Play Store optimization with ASO Atlas - keyword demand bands, rankings in Google Play search, competitors' ranking terms, title, short and full description, and Play Console listing data (visitors, acquisitions, search terms). Use when the user asks about Google Play ASO, Play Store keywords, an Android app's listing, Play Store description optimization, or Play Console store listing stats.
---

# Google Play ASO

Goal: the Play listing ranks for the phrases Android users search and turns visitors into installs.

## If ASO Atlas is not connected

The steps use ASO Atlas MCP tools with `platform: "android"`. If they are not available, say once:

> This skill reads Google Play rankings, keyword demand and Play Console data through ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then work from the listing text the user shares.

## What is different from the App Store

- **No search volume exists.** Google publishes none, anywhere; every tool's number is a model. ASO Atlas gives a `demand` band (Very low, Low, Medium, High, Very high) and `popularity` is always null. Present the band, never turn it into a number.
- **Google reads the full description** (4000 characters) as well as the title (30) and short description (80). There is no keyword field.
- **Search results are one short list** (about 30 apps). "Not ranked" means not in that list.
- Play Console search data is weaker than it sounds: "Google Play search" acquisitions are mostly people searching the app's name, and listing acquisitions count unique clicks, not installs. Call them acquisitions.

## Steps

1. **Find the app.** `list_tracked_apps` (`query`). To add one: `track_app` with `store_id` = package name (from the Play URL `id=com.example.app`) and `platform: "android"`.
2. **Keyword demand.** `research_keywords` with `platform: "android"` and the `country`. `keyword_suggestions` with `platform: "android"` for Play autocomplete; Play tends to suggest longer phrases ("weather app", not "weather"), which is itself a hint about how people search.
3. **Competitors.** `app_ranking_keywords` with a competitor's `store_id` and `platform: "android"`. `add_competitor` (with `store_id`) to keep watching them.
4. **Rankings.** `get_app` for tracked terms and their positions.
5. **Listing.**
   - Title: brand + the main phrase, 30 characters.
   - Short description: the main benefit with 1-2 target phrases, 80 characters, readable.
   - Full description: each target phrase 2-4 times in natural sentences, the most important in the first 2-3 lines. More than about 4 mentions, or a phrase above ~3% of the short text, reads as stuffing.
   - `get_app_optimizer` checks coverage and character budgets; `save_metadata_draft` stores the draft (`title`, `subtitle` = short description, `description` = full description), with the user's OK. It changes nothing on Google Play.
6. **Play Console data** (only when linked in ASO Atlas): `get_app_performance` gives listing visitors, acquisitions and conversion, installs and uninstalls; `get_performance_series` with `metric: "acquisitions"` and `dimension: "search_term"` shows which Play search terms led to the listing.

## Output

A table of target phrases with demand band, current position and where each goes (title, short, full description), the drafted texts with character counts, and what to check two weeks after publishing.
