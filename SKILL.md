---
name: battle-cats
description: Offline knowledge base for The Battle Cats (PONOS mobile game) - the full Battle Cats wiki (every cat, enemy, stage, event, gacha, mechanic) plus community guides, tier lists and priority lists. Use it for ANY Battle Cats question instead of answering from memory - unit stats, talents, true forms, catfruit, how to beat a stage or advent boss, what to upgrade or true-form next, progression through EoC/ItF/CotC/SoL/UL/ZL, Gamatoto, cat food, XP, catseyes, talent orbs, game mechanics, slang like "TF", "LD", "NP".
---

# The Battle Cats knowledge base

An offline copy of **The Battle Cats Wiki** (battlecats.miraheze.org) and the main **community guides**, as plain Markdown. All paths below are relative to the skill's folder, or to the repo root on GitHub.

## Start here: three maps

| File | Use it for | Size |
| --- | --- | --- |
| `INDEX.md` | Facts: where a cat, enemy, stage or category lives; wiki hub pages; every guide in one line | 10 KB |
| `TOPICS.md` | Advice and explanations: question -> the guide file and section that answers it (progression, upgrade priorities, bosses, gacha, mechanics) | 10 KB |
| `wiki/aliases/<first letter>.md` | Turning a nickname, evolved/true form or abbreviation into a page name | 2–9 KB |

Read the map that fits the question, then open only the one to three files it points to. For "what should I…" or "how do I…" questions, start with `TOPICS.md`. For "what are the stats or costs of…" questions, start with `INDEX.md`.

## Two ways to read it

**If the files are on disk** (the skill is installed: you can see `SKILL.md` in its base directory), use Grep, Glob and Read with absolute paths built from that folder. Grep, then Read only around the hits. Most answers take 1–3 tool calls. Run independent Greps in parallel.

**If they aren't** (you were pointed at the GitHub repo), **don't clone the repo**: it is about 90 MB and 9,000 files. Fetch single files over HTTP instead:

```
https://raw.githubusercontent.com/httpsWina/supreme-lamp/main/<path>
```

- **Encode the path** like `encodeURIComponent`, one segment at a time: space `%20`, `#` `%23`, `%` `%25`, `&` `%26`. Keep the `/` between folders. Example: `wiki/rendered/Bahamut%20Cat%20(Special%20Cat).md`.
- **Fetch the raw text with curl or your HTTP tool.** A tool that summarises pages can drop stat values: ask it for the exact lines you need.
- **No grep remotely.** Instead:
  - Resolve names with the page-naming rules below or `wiki/aliases/<letter>.md`.
  - List groups with `wiki/categories/<Category>.md`.
  - Find advice through `TOPICS.md`.
- **A 404 usually means the name is wrong.** Check the alias file, or the category list the page should be in.
- **Listing a whole folder** is one request: `https://api.github.com/repos/httpsWina/supreme-lamp/git/trees/main?recursive=1` (all ~9,000 paths, about 1 MB). Only use it when nothing else works.
- **Many lookups in one area?** Fetch just that folder, without the images:

  ```
  git clone --depth 1 --filter=blob:none --sparse https://github.com/httpsWina/supreme-lamp
  cd supreme-lamp
  git sparse-checkout set --no-cone '/*.md' '/sites/bc-guides/*.md' '/sites/guides/*.md'
  ```

  Then grep locally. Under 2 MB is downloaded for the guides. Don't check out `wiki/articles/` (52 MB) unless you really need to search all of it.

### What's in each folder

| Folder | What | Files | Fetch whole? |
| --- | --- | --- | --- |
| `wiki/articles/` | Every wiki article as wikitext: cats, enemies, stages, events, mechanics | 7,789 | Fetch single pages only |
| `wiki/rendered/` | Computed cat stats at levels, talents, upgrade costs, TF materials | 895 | Fetch single pages only |
| `wiki/aliases/` | `alias -> page`, one file per first letter (`a.md` … `z.md`, `0-9.md`) | 27 | Yes (small) |
| `wiki/categories/` | The article files in each category, one file per category | 685 | Yes (most are small) |
| `wiki/ALIASES.md`, `wiki/CATEGORIES.md` | All aliases in one file (105 KB); every category name with its count (18 KB) | 2 | Locally: Grep only. Remotely: use `wiki/aliases/` instead |
| `sites/bc-guides/` | r/battlecats helper team guides, current | 70 | Yes (text) |
| `sites/guides/` | YouTube transcripts, imgur charts, Google Docs | 19 | Yes (text) |
| `sites/reddit/` | r/battlecats tutorial posts with their comments | 10 | Yes |
| `sites/thanksfeanor/` | Older copies of the bc-guides documents; `xpcurves/` (XP cost per level) | 16 + 68 | Yes |
| `*/images/` | Pictures already transcribed into the pages | | No |

## Finding pages

- **File names are page titles**, with `/ : * ? " < > |` turned into `_` (`Doge/Encounters` → `Doge_Encounters.md`).
  - Cat pages are `<first form> (<Rarity> Cat).md`: `Bahamut Cat (Special Cat).md`, `Cat (Normal Cat).md`.
  - Main-chapter stages are `<Stage> (<Chapter>).md`.
  - Enemy appearances are `<Enemy>_Encounters.md`.
- **Evolved and true forms, nicknames, abbreviations:** look them up in `wiki/aliases/<first letter>.md`, which lists the alias -> page (`Awakened Bahamut Cat -> Bahamut Cat (Special Cat)`). Locally you can also Grep `wiki/ALIASES.md` or Glob `wiki/articles/*Bahamut*.md`.
- **A group** (all anti-Red cats, all Uncanny Legends stages): `wiki/categories/<Category>.md` lists its article files. Exact category names are in `wiki/CATEGORIES.md`. Locally you can also Grep `"Anti-Red Cats"` in `wiki/articles` (each file's `categories:` front matter) with files_with_matches.
- **Size:** most pages are small (median 3 KB; cat pages 8–25 KB) and fine to read whole. A few are 50–190 KB: `*_Encounters.md`, `Cat Release Order.md`, `Special Abilities.md`, `Legend Stages.md`, `sites/thanksfeanor/advents.md`, `sites/bc-guides/gamatoto-mechanics.md`. Grep inside them locally. Remotely, fetch them only when needed and read just the part you're after.
- Only the Markdown pages are content. Ignore any build files if present (`*.json`, `_raw/`, `transcriptions/`, `tools/`).
- Don't spawn subagents for lookups: a direct Grep or fetch is faster.

## Reading wiki pages

Articles (`wiki/articles/`) are MediaWiki wikitext, English only. The data sits in template parameters, one `|param = value` per line.

- **Cats:**
  - `{{Cat Info}}`: ID, rarity, form names.
  - `{{Cat Stats 1.2}}`: `Normal/Evolved/True ...` `Base HP`, `Base AP`, `Range`, `Foreswing`, `Attack Cooldown`, `Speed`, `KB`, `Cost`, `Recharge`, `Abilities`.
  - `{{Upgrade Cost}}`, `{{Job}}` (role), `{{CatCombo}}`.
  - Then the `==Strategy/Usage==`, `==Talents==` and `==Trivia==` sections.
- **Cat stats at a level:** `wiki/rendered/<same file name>.md` has the computed sections as the wiki shows them:
  - `## Stats`: HP and damage at Lv.30 etc., DPS, attack frequency in seconds.
  - `## Talents`: effects, NP costs.
  - `## Upgrade Cost`, `## Catfruit Evolution` (materials) and `## Evolution`.

  **Use these numbers rather than computing them from base stats.**
- **Enemies:** `{{Enemy Stats}}` gives `Health`, `Attack Power`, `Attack Range`, `Time Between Attacks`, `Foreswing`/`Backswing`, `Movement Speed`, `Knockback`, `Ability` and `Element` (the trait). These are at 100% magnification: multiply HP and attack by the stage's magnification. `<Enemy>_Encounters.md` lists every stage the enemy appears in.
- **Stages:** `{{Stage Info}}` or `{{Story Info}}` gives:
  - `energy`, `enemy castle hp`, `boss`, `XP`, `max enemies`, `restriction`.
  - `enemies`, as `{{Magnification|Enemy|150%}}`.
  - `treasure`/rewards.

  A `2`/`3` suffix means Chapter 2/3, or later crowns. `==Battleground==` has exact spawn timings; `==Strategy==` has player advice. Zombie Outbreak versions are `<Stage> (<Chapter>)_Outbreak.md`.
- **Units of measure:** times are in frames, **30f = 1 second**. Range and speed are in game units.
- **Links** look like `[[Target page|shown text]]`, where the target is the real page name: `[[Cow Cat (Normal Cat)|Giraffe Cats]]` means Cow Cat.
- **Front matter** has `source` (the live URL), `last_edited` and `categories`.

## Guides

`TOPICS.md` maps questions to these files and their sections.

- `sites/bc-guides/`: the r/battlecats helper team's current guides. **Use these first.** They cover:
  - Progression (`progress-outline`, `itf`, `cotc`).
  - Every advent boss (`advents_<boss>`) and Crazed/Manic/Li'l unlocks (`unlockables_*`).
  - Aku Realms, Underground Labyrinth and Legend Quest.
  - TF, talent and orb priorities.
  - The glossary (`terminology`).
  - Mechanics: attacks, levelling, Gamatoto, cannons, combos.

  `eoc.md` and `behemoth-culling.md` are empty upstream.
- `sites/guides/`:
  - YouTube transcripts: beginner guide, XP, enemy spawning, waves.
  - imgur charts: TF guides per material, uber viability lists, catseye boosting.
  - Google Docs: surge, talent orbs, item drop rates, Courier Cat, seed tracking, exploits.
- `sites/reddit/`: r/battlecats tutorial posts **with their comment threads**. The comments often correct the post. Check `posted:`: most are from 2020–2022.
- `sites/thanksfeanor/`: older versions of the bc-guides documents, plus `xpcurves/` (XP cost per level for every XP curve).
- **Images** each have a text transcription inline (`> **Image transcription:**`), so text search finds what's in pictures.
  - The transcriptions are machine-made. Tier lists of unnamed cat portraits are the least reliable (names are marked `(?)`). Say so when an answer depends on one.
  - Open the image itself (the path in the `![image](images/<sha>.png)` link above the transcription) only to check a doubtful transcription.

## Answering

- **Look numbers up; don't recall them.** Stats, costs, magnifications, drop rates and talent values change between versions.
- **The wiki for facts, the guides for advice** (what to upgrade, how to beat a stage, progression).
  - When a guide contradicts the wiki on a fact, trust the wiki and mention the difference.
  - When wiki pages contradict each other, say so.
- **Cite** the file(s) you used. Give the `last_edited` / `posted` / `fetched` date when freshness matters (recent units, balance changes, events). Data is as of the dates in the front matter; newer content isn't here.
- **Use the player's terms back to them** (TF, NP, CotC, UL). Decode slang with `sites/bc-guides/terminology.md` and `wiki/aliases/`.
- Stop once you have a sourced answer.

Not included: Reddit posts that weren't saved by hand, the bc-guides site's own pages beyond its repo, Discord links, interactive tools (seed tracker, mission locator), and videos without captions.
