---
title: Search in the Simple Pager
description: Find text in NeoMutt's simple pager using regular expression search, repeat, and reverse search
keywords: simple pager, search, regex, search-next, search-reverse, search-opposite, search_context, pager_context
---

(how-simple-search)=
# Search in the Simple Pager

The [Simple Pager](tour-simple) supports regular-expression searching to locate text in help screens, logs, command dumps, and other output.

## Functions

| Function            | Default Keys | Description                                 |
|---------------------|--------------|---------------------------------------------|
| `<search>`          | {kbd}`/`     | Search for a regular expression             |
| `<search-reverse>`  | {kbd}`Alt-/` | Search backwards for a regular expression   |
| `<search-next>`     | {kbd}`n`     | Search for next match                       |
| `<search-opposite>` |              | Search for next match in opposite direction |

## Basic Search

1. Press {kbd}`/` to open the search prompt.
2. Type a regular expression (e.g. `color` or `bind.*index`).
3. Press {kbd}`Enter` — the pager jumps to the first match.
4. Press {kbd}`n` to move to the next match.

To search backwards, press {kbd}`Alt-/` instead of {kbd}`/`.

After a forward search, `<search-opposite>` (no default key) jumps to the previous match.
After a backward search, it jumps to the next match forward.

## Search Context ([`$search_context`](cfg-search-context))

By default, matches are displayed at the top of the screen.
Set [`$search_context`](cfg-search-context) to show a few lines above the match for context:

```neomuttrc
# Show 2 lines above search matches
set search_context = 2
```

[`$pager_context`](cfg-pager-context) also affects search result positioning — see {ref}`how-simple-navigation`.

## Binding `<search-opposite>`

`<search-opposite>` has no default key.
Bind it if you frequently search in both directions:

```neomuttrc
bind pager N search-opposite
```

## See Also

- {ref}`how-simple-navigation` — scrolling and paging
- {ref}`how-simple-config` — configuring display options
- [Generic Functions](menu-generic) — full function reference
