---
name: prelaunch-aso
description: Prepare an app's App Store or Google Play launch before release with ASO Atlas - pick the name, subtitle and keywords from measured demand, set up keyword tracking from day one, and get analytics and in-app feedback working in TestFlight builds. Use when the user is about to launch an app, naming a new app, choosing launch keywords, writing the first listing, or asks what to do before submitting to the App Store or Google Play.
---

# Pre-launch ASO

Goal: on release day the listing already targets winnable keywords, rankings are tracked from the first night, and the app reports how its first users behave.

## If ASO Atlas is not connected

The steps use ASO Atlas MCP tools (`research_keywords`, `track_app` with `unreleased: true`, `add_keywords`, `enable_analytics`). If they are not available, say once:

> This skill sets up keywords, tracking and analytics for your launch with ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then help with the naming and listing text from the method, and say keyword choices are unmeasured.

## Steps

1. **Add the app before it exists in the store.** `track_app` with `unreleased: true` and its Apple ID from App Store Connect (General > App Information) or its Google Play package name (`store_id`, `platform: "android"`), plus `name` if the app is not in the user's connected App Store Connect account. It shows as `listing_status: "prelaunch"`: no ranks, ratings or store data yet, and that is expected.
2. **Find the launch keywords** with the `aso-keyword-research` skill. For a new app with no ratings, difficulty matters more than usual: aim for difficulty under ~30 and popularity 20-50. Head terms come later, once the app has ratings.
3. **Name and subtitle.**
   - App Store name: 30 characters, brand + the main keyword phrase. Check the name is not already taken by another app in the main storefronts (search the store).
   - Subtitle: 30 characters, the next phrase as a benefit.
   - Keyword field: 100 characters of single words not used in the name or subtitle.
   - Google Play: title 30, short description 80, full description with each target phrase 2-4 times. See the `aso-metadata` and `google-play-aso` skills.
   - `save_metadata_draft` keeps the drafts in ASO Atlas per storefront (with the user's OK).
4. **Track from day one.** `add_keywords` for the chosen terms in each launch storefront. The first nightly rank check after release shows where the app enters.
5. **Measure the first users.** `enable_analytics`, then `get_analytics_integration_prompt` for the code steps; `verify_analytics_install` confirms TestFlight or debug events arrive (debug events are flagged). Optionally `enable_feedback` and `get_feedback_integration_prompt` for an in-app feedback form, so early users report problems in the app instead of in 1-star reviews.
6. **Launch-week check.** After release, the `aso-weekly-review` skill shows entry ranks; the `onboarding-funnel` skill shows where first installs drop off.

## Launch checklist

- Name, subtitle and keyword field filled to the character budget, no repeated words.
- Keywords tracked in every storefront you launch in.
- Screenshots: the first two carry the main benefit in large text; most users never swipe further.
- Analytics events arriving from a TestFlight or debug build.
- A way to ask happy users for a rating (after a success moment, not at first launch).
