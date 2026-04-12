---
title: Navigate the Simple Pager
description: Scroll, page, and jump through text in NeoMutt's simple pager using keyboard shortcuts
keywords: simple pager, navigation, scroll, page, half-page, top, bottom, pager_context, next-page, previous-page, next-line, previous-line, half-up, half-down
---

(how-simple-navigation)=
# Navigate the Simple Pager

The [Simple Pager](tour-simple) displays help screens, command dumps, logs, and other read-only text.
This guide covers how to move through that content.

## Functions

| Function          | Default Keys                                 | Description             |
|-------------------|----------------------------------------------|-------------------------|
| `<top>`           | {kbd}`<Home>`, {kbd}`=`                      | Jump to the top         |
| `<bottom>`        | {kbd}`<End>`, {kbd}`*`                       | Jump to the bottom      |
| `<next-page>`     | {kbd}`<PageDown>`, {kbd}`<Right>`, {kbd}`z`  | Move to the next page   |
| `<previous-page>` | {kbd}`<PageUp>`, {kbd}`<Left>`, {kbd}`Z`     | Move to the previous page |
| `<half-down>`     | {kbd}`]`                                     | Scroll down 1/2 page    |
| `<half-up>`       | {kbd}`[`                                     | Scroll up 1/2 page      |
| `<next-line>`     | {kbd}`>`                                     | Scroll down one line    |
| `<previous-line>` | {kbd}`<`                                     | Scroll up one line      |

## Page Overlap ([`$pager_context`](cfg-pager-context))

By default, paging forward shows the next screenful starting from the last line on screen.
Set [`$pager_context`](cfg-pager-context) to keep a few lines of overlap so you don't lose your place:

```neomuttrc
# Keep 3 lines of overlap when paging forward or backward
set pager_context = 3
```

With `pager_context = 3` on a 10-line pager, pressing {kbd}`z` (`<next-page>`) retains the bottom 3 lines at the top of the next page.

## Rebinding Keys

You can reassign navigation keys to suit your workflow.
For example, to use Vim-style {kbd}`Ctrl-D` and {kbd}`Ctrl-U` for half-page scrolling:

```neomuttrc
bind pager \Cd half-down
bind pager \Cu half-up
```

## See Also

- [Simple Pagers](tour-simple) — what the simple pager is and where it appears
- {ref}`how-simple-search` — searching within the simple pager
- {ref}`how-simple-config` — configuring display options
- [Generic Functions](menu-generic) — full function reference
