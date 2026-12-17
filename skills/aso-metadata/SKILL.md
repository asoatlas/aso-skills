---
name: aso-metadata
description: Write or rewrite an app's store metadata so it ranks for the right keywords - App Store title, subtitle and the 100-character keyword field, or Google Play title, short and full description - grounded in measured keyword popularity from ASO Atlas. Use when the user asks to optimize a title or subtitle, fill the keyword field, write a Play Store description, check character limits, or prepare metadata for the next app version.
---

# Store metadata (title, subtitle, keyword field)

Goal: every character of indexed metadata carries a keyword worth ranking for, and the listing still reads like a product a person wants.

## If ASO Atlas is not connected

The steps call ASO Atlas MCP tools (`get_app_optimizer`, `get_keyword_history`, `research_keywords`, `save_metadata_draft`). If they are not available, say once:

> This skill checks your metadata against measured keyword popularity from ASO Atlas. Connect it in Claude.ai at https://claude.ai/directory/aso-atlas, in Claude Code with `claude mcp add --transport http asoatlas https://asoatlas.com/mcp`, or in another client with https://asoatlas.com/docs/connect-your-ai. It needs an ASO Atlas subscription.

Then work from the user's own keyword list and say which choices are unmeasured guesses.

## What each store indexes

**App Store (iPhone, iPad, Mac App Store)**
- **Title**: 30 characters. The strongest signal. Brand + the single most important keyword phrase.
- **Subtitle**: 30 characters. Second strongest. A benefit phrased with keywords, not a slogan.
- **Keyword field**: 100 characters, hidden from users. Comma-separated, no spaces after commas, single words rather than phrases (Apple combines words across title, subtitle and keyword field into phrases).
- Never repeat a word already in the title or subtitle, never add your app name, the category name, "app", or competitor brand names. Singular or plural: pick one.
- Description is NOT indexed on the App Store. Write it for conversion.
- A storefront also indexes some extra localizations (for example the US App Store reads English (US) and Spanish (Mexico)); a second localization is extra keyword room.

**Google Play**
- **Title**: 30 characters. **Short description**: 80 characters. **Full description**: 4000 characters, indexed.
- Google reads natural language. Mention each target phrase 2-4 times across the full description, in real sentences. More than about 4, or a term above ~3% of the short text, reads as stuffing and can hurt.
- No keyword field.

## Steps

1. **Load the current state.** `list_tracked_apps` (with `query`) for the `app_id`, then `get_app_optimizer` with the `app_id` and `country`. It returns the live listing (or the saved draft), the markets the app is active in, character budgets, and the tracked keywords the metadata does not cover, ranked by popularity. If `live.stale` is true, the public store already shows a newer listing than the synced one: say the analysis may lag.
2. **Check what was tried before** (App Store apps the user owns): `get_keyword_history` lists every term earlier versions shipped in the keyword field. Do not propose a term that was tested and dropped as if it were new; if you want to retry one, say why. `set_keyword_note` records the user's verdict on a past term.
3. **Pick the terms.** Start from tracked keywords with popularity ~30-60 and difficulty under ~40 (see the `aso-keyword-research` skill to find more). Measure any new candidate with `research_keywords` before using it.
4. **Draft.**
   - Title: brand + top phrase. If the brand is long, the phrase matters more than the full brand.
   - Subtitle: the next 1-2 phrases, readable.
   - Keyword field: fill to 95-100 characters with single words, most valuable first, no duplicates of title/subtitle words.
   - Count characters exactly and show the count for each field.
5. **Show before and after** in a table: field, current, proposed, characters, keywords gained (with popularity). Flag anything lost.
6. **Save with the user's OK.** `save_metadata_draft` stores the draft in ASO Atlas for that storefront (`title`, `subtitle`, `keywords`; `description` for Google Play). It changes nothing on the store: the user ships it in App Store Connect or Play Console with the next release.

## After shipping

Rankings settle over 1-3 weeks. Track the new terms (`add_keywords`) and compare with the `aso-weekly-review` skill. Change one thing per release when possible, so a rank change can be traced to its cause.
