---
name: aso-competitor-gap
description: Compare an app with its App Store or Google Play competitors using ASO Atlas data - which keywords they rank for that the app does not, how strong they are, and what changed in their listings. Use when the user asks about competitors, a keyword gap, "what keywords does app X rank for", who ranks for a term, or how to take traffic from a rival app.
---

# Competitor keyword gap

Goal: the terms where a competitor proves there is demand and this app could rank too, plus what to learn from their listing.

## If ASO Atlas is not connected

The steps use ASO Atlas MCP tools (`app_ranking_keywords`, `get_app`, `add_competitor`, `research_keywords`). If they are not available, say once:

> This skill looks up which keywords any App Store or Google Play app ranks for, through ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then compare the public listings the user shares, and do not claim rankings you could not check.

## Steps

1. **Choose competitors.** Ask the user, or find them: `research_keywords` on the app's 2-3 core terms returns who ranks at the top. Prefer apps of similar size: a gap against the category leader is mostly brand demand you cannot take.
2. **Get what they rank for.** `app_ranking_keywords` with the competitor's `itunes_id` (App Store; add `platform: "mac"` for the Mac App Store) or `store_id` + `platform: "android"` (Google Play), and the `country`. Each row has the position, popularity and difficulty. A small result means limited index coverage, not proof the app ranks nowhere.
3. **Get the app's own side.** For a tracked app, `get_app` lists its keywords and a ready-made keyword gap (terms tracked competitors rank for that the app does not track). For an untracked app, `app_ranking_keywords` with its id.
4. **Build the gap table**: term, competitor's position, popularity, difficulty, does our app rank (position or no), relevant to our app (yes, partly, no).
5. **Pick targets.** Keep terms that are relevant, popularity ~30-60, difficulty under ~40, and where the competitor ranks without an exact title match (their position comes from weaker signals, so it is beatable). Drop the competitor's own brand name.
6. **Read the listing.** Compare title and subtitle phrasing: which keywords did they put in indexed fields? Their choices show what is working for them.
7. **Act, with the user's OK.** `add_competitor` to keep watching them (their listing changes then show in the weekly review), `add_keywords` for the chosen targets, then the `aso-metadata` skill to place them.

## Output

A short summary (who the real competitors are, how big the gap is), the gap table limited to the 15-25 best rows, and 3-5 concrete targets with where each should go in the metadata.
