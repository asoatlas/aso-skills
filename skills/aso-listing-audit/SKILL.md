---
name: aso-listing-audit
description: Audit an App Store or Google Play listing with real data from ASO Atlas and return a prioritized fix list - keyword coverage, rankings, ratings, competitors and, when connected, the App Store Connect conversion funnel. Use when the user asks for an ASO audit, "why is my app not ranking", "why are downloads low", a listing review, or an ASO health check.
---

# ASO listing audit

Goal: the 3-5 changes that will move this app the most, each backed by a number. Not a 40-point checklist.

## If ASO Atlas is not connected

The audit reads the app's data through ASO Atlas MCP tools (`get_app`, `get_app_optimizer`, `get_app_performance`, `get_weekly_review`). If they are not available, say once:

> This audit reads your rankings, keyword coverage and App Store Connect funnel from ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then audit the public listing the user shares (text and screenshots) and label every judgment as unmeasured.

## Steps

1. **Find the app.** `list_tracked_apps` with `query`. If it is not tracked, offer `track_app` (App Store id from the store URL `id123456789`, or the Google Play package name with `platform: "android"`). A `listing_status` of `prelaunch` means the app is not released: use the `prelaunch-aso` skill instead.
2. **Visibility.** `get_app` returns every tracked keyword with current and best rank, popularity and difficulty, the competitors, and the keyword gap.
   - How many tracked terms are in the top 10, top 11-50, not ranked?
   - Terms ranked 11-30 with popularity 30+ are the cheapest wins: one metadata change can lift them into the top 10.
   - Few tracked keywords (under ~15) is itself a finding: you cannot improve what you do not measure.
3. **Metadata coverage.** `get_app_optimizer` with `app_id` and `country`: character budgets used, tracked terms missing from indexed fields, duplicates. Unused characters in the title, subtitle or keyword field are free ranking room.
4. **Conversion** (only when App Store Connect or Google Play Console is connected; otherwise skip and say so). `get_app_performance` gives impressions, product page views, downloads and conversion, with period-over-period change and search vs browse split.
   - High impressions, low page views: icon, title or first screenshot fail in search results.
   - Page views fine, low conversion: screenshots, ratings or price fail on the product page.
   - Most downloads from search: keyword work pays directly here.
5. **Ratings and reviews.** Rating and count from `get_app`; recent 1-2 star excerpts from `get_weekly_review`. A rating under ~4.0 caps conversion whatever the keywords.
6. **Competitors.** If none are tracked, suggest 2-3 and add them with the user's OK (`add_competitor`). The keyword gap shows what they rank for and this app does not.

## Report format

1. One-line verdict: the main bottleneck (visibility, metadata, conversion or ratings).
2. Table of findings: finding, the number behind it, impact (high, medium, low), fix.
3. The 3-5 fixes in order, each with the expected effect and how to check it later.

Keep it honest: if a metric is missing, say it is missing; do not estimate store traffic you cannot see. Performance changes after a metadata update are correlational, say so.
