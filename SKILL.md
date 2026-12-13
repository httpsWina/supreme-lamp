---
name: battle-cats
description: Offline knowledge base for The Battle Cats (PONOS mobile game) - the full Battle Cats wiki (every cat, enemy, stage, event, gacha, mechanic) plus community guides, tier lists and priority lists. Use it for ANY Battle Cats question instead of answering from memory - unit stats, talents, true forms, catfruit, how to beat a stage or advent boss, what to upgrade or true-form next, progression through EoC/ItF/CotC/SoL/UL/ZL, Gamatoto, cat food, XP, catseyes, talent orbs, game mechanics, slang like "TF", "LD", "NP".
---

# The Battle Cats knowledge base

This skill's folder (the base directory shown when the skill loads) holds an offline copy of **The Battle Cats Wiki** (battlecats.miraheze.org) and the main **community guides**, as plain Markdown. All paths below are relative to that folder; give Grep/Glob/Read absolute paths built from it.

**Start with `INDEX.md`** (12 KB): the lookup table by question type, hub pages, useful categories, and a one-line catalog of every guide. It's small enough to read whole.

## How to search
- **Grep, then Read only around the hits.** Most answers take 1–3 tool calls. Run independent Greps in parallel (wiki and guides at once). Use `-i`, `-n`, `-C 5` to `-C 20`, `glob: "*.md"`.
- **Find pages by name with Glob:** `wiki/articles/*Bahamut*.md`. Cat pages are `<first form> (<Rarity> Cat).md` (`Bahamut Cat (Special Cat).md`, `Cat (Normal Cat).md`); evolved/true forms, nicknames and abbreviations are in `wiki/ALIASES.md` (Grep it: `Awakened Bahamut Cat -> Bahamut Cat (Special Cat)`). File names are page titles with `/ : * ? " < > |` turned into `_` (`Doge/Encounters` → `Doge_Encounters.md`).
- **List a group** (all anti-Red cats, all Uncanny Legends stages): Grep `"Anti-Red Cats"` in `wiki/articles` with files_with_matches; the category is in each file's `categories:` front matter. Exact category names: `wiki/CATEGORIES.md`.
- **Size:** most pages are small (median 3 KB, cat pages 8–25 KB) and fine to Read whole. Grep inside the few big ones instead: `*_Encounters.md`, `Cat Release Order.md`, `Special Abilities.md`, `Legend Stages.md`, `sites/thanksfeanor/advents.md` (50–190 KB). Only Grep `wiki/ALIASES.md` and `wiki/CATEGORIES.md`, never read them whole.
- Only the Markdown pages are content: don't open `images/` unless checking a transcription (see below), and ignore any build files (`*.json`, `_raw/`, `transcriptions/`, `tools/`) if present.
- Don't spawn subagents for lookups; direct Grep is faster.

## Reading wiki pages
Articles (`wiki/articles/`) are MediaWiki wikitext, English only. The data sits in template parameters, one `|param = value` per line:
- **Cats:** `{{Cat Info}}` (ID, rarity, form names), `{{Cat Stats 1.2}}` (`Normal/Evolved/True ...` `Base HP`, `Base AP`, `Range`, `Foreswing`, `Attack Cooldown`, `Speed`, `KB`, `Cost`, `Recharge`, `Abilities`), `{{Upgrade Cost}}`, `{{Job}}` (role), `{{CatCombo}}`; then `==Strategy/Usage==`, `==Talents==` discussion, `==Trivia==`.
- **Cat stats at a level:** `wiki/rendered/<same file name>.md` has the computed sections as the wiki shows them: `## Stats` (HP/damage at Lv.30 etc., DPS, attack frequency in seconds), `## Talents` (effects, NP costs), `## Upgrade Cost`, `## Catfruit Evolution` (materials), `## Evolution`. **Prefer it to computing from base stats.**
- **Enemies:** `{{Enemy Stats}}` (`Health`, `Attack Power`, `Attack Range`, `Time Between Attacks`, `Foreswing`/`Backswing`, `Movement Speed`, `Knockback`, `Ability`, `Element` = trait) at 100% magnification: multiply HP and attack by the stage's magnification. `<Enemy>_Encounters.md` lists every stage it appears in.
- **Stages:** `{{Stage Info}}` or `{{Story Info}}` (`energy`, `enemy castle hp`, `enemies` as `{{Magnification|Enemy|150%}}`, `boss`, `treasure`/rewards, `XP`, `max enemies`, `restriction`; suffix `2`/`3` = Chapter 2/3 or later crowns). `==Battleground==` has exact spawn timings, `==Strategy==` the player advice. Main-chapter stages are `<Stage> (<Chapter>).md`; Zombie Outbreak versions `<Stage> (<Chapter>)_Outbreak.md`.
- **Units:** times are in frames, **30f = 1 second**. Range and speed are in game units.
- Links look like `[[Target page|shown text]]`: the target is the real page name (`[[Cow Cat (Normal Cat)|Giraffe Cats]]` means Cow Cat).
- Front matter has `source` (live URL), `last_edited`, `categories`.

## Guides
- `sites/bc-guides/`: the r/battlecats helper team's current guides (progression, every advent boss, Aku Realms, Underground Labyrinth, Behemoth Culling, Crazed/Manic/Li'l unlocks, TF/talent/orb priority, glossary, attack/levelling/Gamatoto mechanics, cannons, combos). **Prefer these.**
- `sites/thanksfeanor/`: older versions of the same documents, plus `xpcurves/` (XP cost per level for every XP curve).
- `guides/`: YouTube transcripts, imgur charts (TF guides per material, uber viability lists), Google Docs (surge, talent orbs, item drop rates, Courier Cat, seed tracking, exploits).
- `sites/reddit/`: r/battlecats tutorial posts **with their comment threads**; comments often correct the post. Check `posted:`; several are from 2020–2021.
- Images: each one has a text transcription inline (`> **Image transcription:**`), so Grep finds what's in pictures. They're machine-made: tier lists of unnamed cat portraits are the least reliable (names marked `(?)`). Say so when an answer depends on one. Open the image itself (path in the `![image](images/<sha>.png)` link above the transcription) only to check a doubtful transcription.

## Answering
- **Look numbers up; don't recall them.** Stats, costs, magnifications, drop rates and talent values change between versions.
- **The wiki for facts, the guides for advice** (what to upgrade, how to beat a stage, progression). When a guide contradicts the wiki on a fact, trust the wiki and mention the difference. When wiki pages contradict each other, say so.
- **Cite** the file(s) you used, and the `last_edited` / `posted` / `fetched` date when freshness matters (recent units, balance changes, events). Data is as of the dates in the front matter; newer content won't be here.
- Use the player's terms back to them (TF, NP, CotC, UL), with `sites/bc-guides/terminology.md` and `wiki/ALIASES.md` to decode slang.
- Stop once you have a sourced answer.

Not included: Reddit posts that weren't saved by hand, the bc-guides site's own pages beyond its repo, Discord links, interactive tools (seed tracker, mission locator), videos without captions.
