# The Battle Cats knowledge base (Claude skill)

An offline, searchable copy of The Battle Cats Wiki (battlecats.miraheze.org) plus the main r/battlecats community
guides. With it, Claude answers Battle Cats questions from sourced pages instead of memory.

## Install

Put this folder where your agent loads skills, named `battle-cats`:

- Claude Code, every project: `~/.claude/skills/battle-cats/`
- Claude Code, one repo: `<repo>/.claude/skills/battle-cats/`

Then ask any Battle Cats question. Claude reads `SKILL.md` (how to search), starts from `INDEX.md` (facts) or
`TOPICS.md` (which guide answers which question), and greps the Markdown.

Without installing: point an agent at `SKILL.md` in this repo. It explains how to fetch single files from GitHub
instead of cloning everything.

## Contents

- `wiki/articles/`: every wiki article (cats, enemies, stages, events, mechanics), English only
- `wiki/rendered/`: computed stats, costs, talents and evolution materials for every cat
- `wiki/aliases/`, `wiki/ALIASES.md`: alternate names (split by first letter, and all in one file)
- `wiki/categories/`, `wiki/CATEGORIES.md`: the articles in each category, and the list of categories
- `TOPICS.md`: questions mapped to the guide file and section that answers them
- `sites/bc-guides/`, `sites/thanksfeanor/`, `sites/reddit/`, `sites/guides/`: community guides, with text transcriptions
  of every image

Content belongs to its authors; the wiki is CC BY-SA 3.0. Every page links to its source.
