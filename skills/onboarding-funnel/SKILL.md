---
name: onboarding-funnel
description: Analyze how new installs move through an app's onboarding to paywall, trial and purchase, and whether they come back, using ASO Atlas analytics events from the app - funnel drop-off, paywall conversion, retention cohorts and version or A/B comparisons. Use when the user asks why users do not pay, onboarding drop-off, paywall conversion, trial rate, retention, or whether a new app version or experiment performs better.
---

# Onboarding and paywall funnel

Goal: the single step where most paying users are lost, and whether a change fixed it. ASO brings the installs; this is what they turn into.

## If ASO Atlas is not connected

This reads events the user's own app sends to ASO Atlas analytics (`list_analytics_apps`, `get_analytics_funnel`, `get_analytics_paywall`, `get_analytics_retention`, `compare_analytics`). If the tools are not available, say once:

> This skill reads your app's onboarding and paywall events through ASO Atlas analytics. Connect ASO Atlas in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

If `list_analytics_apps` shows the app has no analytics yet, offer to set it up: `enable_analytics` (with the user's OK), then `get_analytics_integration_prompt` gives the exact code steps for Swift, Kotlin, Flutter or React Native, and `verify_analytics_install` checks the events arrive.

## Steps

1. `list_analytics_apps`: the user's apps with a 30-day headline (installs, onboarding completion, trial and paid rates).
2. `get_analytics_funnel` for the app and period: every stage in order (install, onboarding start, each onboarding step, onboarding complete, paywall, trial, purchase) with counts and step-to-step rates.
3. Find the biggest absolute loss, not the lowest rate. Losing 40% at step 2 of 8 costs more than losing 60% at the last step if few reach it.
4. `get_analytics_paywall`: paywall viewers, trial and paid rates, refunds and net revenue. Compare paywall-viewer share with completion: a paywall only reached by half the users is an onboarding problem, not a pricing one.
5. `get_analytics_retention`: weekly cohorts and the share back on day 1, 7 and 30. Day 1 under ~25% usually means the first session did not deliver the promised value.
6. `compare_analytics` to test a change: `dimension` `version` (old vs new build), `variant` (two arms of an experiment), `platform` or `country`.

## Reading the results

- When a result is **sampled**, say the numbers are sampled estimates.
- A verdict of **inconclusive** means no evidence yet, not "no difference". Say how much more data it needs.
- Cohorts are installs first seen in the period; a partial week is marked partial, do not compare it as if complete.

## Output

One line with the main leak, a funnel table with counts and rates, and 2-3 concrete changes to test (what to change at that step, how to measure it with `compare_analytics` after release).

For any action that changes settings, connects a revenue provider or deletes a user's data, ask the user first.
