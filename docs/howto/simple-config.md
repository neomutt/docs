---
title: Configure the Simple Pager Display
description: Tune wrap width, word-boundary wrapping, line markers, tilde padding, and external pager for NeoMutt's simple pager
keywords: simple pager, configuration, wrap, smart_wrap, markers, tilde, pager, external pager, display
---

(how-simple-config)=
# Configure the Simple Pager Display

The [Simple Pager](tour-simple) shares several display options with the main [Pager](tour-pager).
This guide covers the settings that control how text appears.

## Variables

| Name                                    | Type    | Default |
|-----------------------------------------|---------|---------|
| [`$wrap`](cfg-wrap)                     | number  | `0`     |
| [`$smart_wrap`](cfg-smart-wrap)         | boolean | `yes`   |
| [`$markers`](cfg-markers)              | boolean | `yes`   |
| [`$tilde`](cfg-tilde)                  | boolean | `no`    |
| [`$pager`](cfg-pager)                  | string  | (empty) |

## Wrap Width ([`$wrap`](cfg-wrap))

Controls the column at which text wraps:

- **Positive value** — wrap at that column
- **Negative value** — leave that many columns empty on the right
- **Zero (default)** — wrap at the terminal width

```neomuttrc
# Wrap at 72 columns for comfortable reading
set wrap = 72
```

## Word-Boundary Wrapping ([`$smart_wrap`](cfg-smart-wrap))

When enabled (the default), lines break at word boundaries rather than mid-word.
Disable it to wrap at the exact screen edge:

```neomuttrc
set smart_wrap = no
```

## Line Markers ([`$markers`](cfg-markers))

When enabled (the default), a `+` is shown at the start of continuation lines.
Disable it for cleaner output:

```neomuttrc
set markers = no
```

:::{tip}
A common combination is `set smart_wrap = yes` with `set markers = no` for clean word-wrapped output.
:::

## Tilde Padding ([`$tilde`](cfg-tilde))

Pad blank lines below the content with `~`, similar to Vim:

```neomuttrc
set tilde = yes
```

## External Pager ([`$pager`](cfg-pager))

Set [`$pager`](cfg-pager) to use an external program (e.g. `less`) instead of NeoMutt's built-in pager:

```neomuttrc
set pager = "less"
```

:::{important}
Using an external pager means you cannot call NeoMutt functions directly from the pager.
Leave it empty (the default) to use the built-in pager.
:::

## neomuttrc

```neomuttrc
# Example NeoMutt config for the simple pager display.

# Wrap at terminal width
set wrap = 0

# Break at word boundaries
set smart_wrap = yes

# No '+' markers on continuation lines
set markers = no

# Pad blank lines with '~'
set tilde = yes

# Use the built-in pager
set pager = ""

# vim: filetype=neomuttrc
```

## See Also

- {ref}`how-text-wrapping` — detailed wrapping examples with visual demos
- {ref}`how-simple-navigation` — scrolling and paging
- {ref}`how-simple-search` — searching within the simple pager
- [Simple Pager Options](ref-cfg-simple) — full config reference
