---
name: aso-weekly-review
description: A weekly ASO check of the user's apps from ASO Atlas - keyword rank gains and drops, keywords entering or leaving the top 10, competitor listing changes, ratings, new reviews and store performance - ending with what is worth doing this week. Use when the user asks "how are my apps doing", "what changed this week", for rank tracking results, a keyword ranking report, or a recurring Monday ASO check.
---

# Weekly ASO review

Goal: in two minutes of reading, the user knows what moved, why it probably moved, and the one or two things worth doing this week.

## If ASO Atlas is not connected

This review reads tracked rankings from ASO Atlas (`get_weekly_review`, `get_dashboard`, `get_app`). If they are not available, say once:

> This review reads your tracked keyword rankings, competitors and store performance from ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

There is no useful version without data, so stop there.

## Steps

1. `get_weekly_review` (optionally with `app_id` for one app). It compares the last 7 days with the 7 before for up to 10 apps and returns `worth_doing`: actions ranked by fixed rules, each with the data that triggered it.
2. For a portfolio, `get_dashboard` adds top-10 and top-50 counts and the 7-day visibility trend per app. It is paged: follow `next_offset` until null.
3. Drill down only where something moved: `get_app` for the keyword table of that app, `get_performance_series` for a metric that changed (when App Store Connect or Google Play Console is connected).

## How to present it

- **Headline per app**, one line: better, worse or flat, and the main reason.
- **Movers**: the biggest gains and drops with term, old and new rank, popularity. Ignore moves of 1-3 places below rank 20; that is noise.
- **Top 10 in and out**: these matter more than any other move.
- **Competitors**: a listing change (title, subtitle) by a competitor in the same week as a drop is a likely cause; say "likely", not "because".
- **Ratings and reviews**: new 1-2 star reviews quoted briefly; a recurring complaint is a product issue, not an ASO one.
- **Worth doing**: present `worth_doing` items as they are, in their order. Do not invent numbers or extra actions beyond them; you may add one suggestion of your own if clearly labeled as yours.

## Reading the numbers

- A tracked keyword with `pending` true has not been measured yet. `current` null means not in the checked results; on Google Play it means the app is not in Google's short result list; for a Mac App Store app with `ranks_only_in_store_top` it means "not in the top 12".
- Google Play and Mac App Store demand is a band (Very low to Very high), never a number.
- Store performance changes after a metadata update are correlational.

Rankings refresh every night, so there is no need to call `refresh_app` before a review. Call it only after the user changed something and wants an early read.
