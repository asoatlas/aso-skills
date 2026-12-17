---
name: aso-market-expansion
description: Decide which App Store countries and languages to localize an app's metadata for next, by comparing measured keyword popularity and difficulty across storefronts with ASO Atlas, and find countries that already send downloads without any keyword work. Use when the user asks about localization, international ASO, which markets to target, translating keywords, or expanding an app to new countries.
---

# Market expansion and localization

Goal: the next 1-3 storefronts where a localized title, subtitle and keyword field will bring the most installs for the least work, with the keywords to use there.

## If ASO Atlas is not connected

The steps use ASO Atlas MCP tools (`research_keywords` per storefront, `get_weekly_review`, `get_app_performance`). If they are not available, say once:

> This skill compares real keyword demand across App Store countries with ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Without data, give only the general method below and do not rank countries.

## Steps

1. **Find markets that already pull.** When App Store Connect or Google Play Console is connected, `get_app_performance` lists top territories, and `get_weekly_review` flags countries sending downloads with no tracked keywords. A country that brings installs with an untranslated listing is the strongest signal there is.
2. **Translate the core terms properly.** Do not translate word for word: ask what a local user would type. Check with `keyword_suggestions` in that `country`, which shows the local autocomplete phrasing.
3. **Measure per storefront.** `research_keywords` with the localized terms and the `country` code (`de`, `fr`, `jp`, `br`...). Compare with the home market: a term at popularity 45 with difficulty 20 in Germany beats a 60/75 term in the US.
4. **Score each candidate country**: sum of popularity of relevant terms with difficulty under ~40, plus a bonus if the country already sends downloads. Show the top 3-5 countries in a table with 3 example terms each.
5. **Use extra localizations.** Some storefronts index more than one language (for example the US App Store reads English (US) and Spanish (Mexico)). A second localization there adds 160 more indexed characters of keywords, even for users who never see it.
6. **Act, with the user's OK.** Track the chosen terms per country (`add_keywords` with the `country`; the same term can be tracked in several markets). Draft the localized metadata with the `aso-metadata` skill, one storefront at a time (`save_metadata_draft` takes the `country`).

## Notes

- Popularity is per storefront. Never reuse US numbers for another country.
- Google Play has one listing per language, not per country, and no measured search volume: demand comes as a band.
- Localized screenshots usually matter as much as localized keywords for conversion.
