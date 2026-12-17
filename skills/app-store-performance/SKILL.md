---
name: app-store-performance
description: Explain how an app is doing from its private App Store Connect or Google Play Console data in ASO Atlas - impressions, product page views, conversion rate, downloads, proceeds, subscriptions, sources and countries - and find where the funnel leaks. Use when the user asks "how is my app doing", why downloads dropped, conversion rate, App Store Connect analytics, proceeds or revenue trends, traffic sources, or the impact of a metadata change.
---

# App Store performance

Goal: answer the user's question about their app's numbers with the funnel stage where it is won or lost, not a wall of metrics.

## If ASO Atlas is not connected

This reads private store data through ASO Atlas (`get_app_performance`, `get_performance_series`). If the tools are not available, say once:

> This skill reads your App Store Connect or Google Play Console numbers through ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai, then connect App Store Connect in ASO Atlas. It needs an ASO Atlas subscription.

If the tools work but return no performance data, App Store Connect (or Play Console) is not connected in the user's ASO Atlas account yet: say that, do not guess numbers.

## Steps

1. `list_tracked_apps` (`query`) for the `app_id`.
2. `get_app_performance` with `app_id` and `days` (7, 30 or 90 fit most questions). It returns the funnel (impressions → product page views → downloads, with rates), search vs browse split, monetization, health and top territories, each with period-over-period change. A universal app can be read by `device`.
3. Find the leak:
   - **Impressions down**: visibility. Check keyword ranks (`get_app`, or the `aso-weekly-review` skill) and seasonality.
   - **Impressions steady, page views down**: the search result card (icon, title, subtitle, first screenshots) lost appeal or a competitor's improved.
   - **Page views steady, downloads down**: product page conversion (screenshots, ratings, price, reviews).
   - **Downloads steady, proceeds down**: monetization, not ASO (paywall, trial, pricing). The `onboarding-funnel` skill covers that when analytics is on.
4. Drill into the stage that moved: `get_performance_series` with `metric` (`impressions`, `product_page_views`, `downloads`, `proceeds`, ...; on Google Play `visitors`, `acquisitions`, `installs`) and optionally a `dimension` (`source_type`, `territory`, `device`, `app_version`, `app_referrer`, `web_referrer`; Play adds `search_term`). One dimension at a time.
5. Line it up with events: a new version, a metadata change, a competitor's change, a feature on the store. Say "coincides with", not "caused", unless the split shows it (for example the whole drop is in one territory or one source type).

## Output

One sentence answer first ("Downloads fell 18% because App Store search impressions fell in the US after the 3.2 update; conversion held"). Then a small table of the funnel this period vs last, then the one drill-down that proves it, then what to do next.

Apple delays data by 1-2 days and some metrics only exist for some days; treat a missing value as unknown, never as zero.
