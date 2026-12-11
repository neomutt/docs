---
title: Pager Functions
description: Key bindings and functions for the NeoMutt pager — scrolling, searching, replying, and navigating within an email message
keywords: neomutt, functions, pager, menu, bindings, keys, reading email, message viewer, scroll, search, reply, forward, skip-quoted, toggle-quoted, next-page, previous-page
---

(menu-pager)=
# Pager Functions

The email reading view that displays a message's contents.
You can scroll, search within the text, and perform many of the same actions as the index.

OpPager OpIndex OpSidebar OpGeneric

| Function                            | Default Keys                                          | Description                              | Inherited From                      |
|-------------------------------------|-------------------------------------------------------|------------------------------------------|-------------------------------------|
| `<exit>`                            | {kbd}`q`                                              | Exit a menu                              | [{bdg-info}`generic`](menu-generic) |
| `<quit>`                            | {kbd}`Q`                                              | Save changes and quit                    | [{bdg-info}`generic`](menu-generic) |
| `<scroll-line-down>`                | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>` | Scroll down one line                     | [{bdg-info}`generic`](menu-generic) |
| `<scroll-line-up>`                  | {kbd}`<Backspace>`                                    | Scroll up one line                       | [{bdg-info}`generic`](menu-generic) |
| `<scroll-page-down>`                | {kbd}`<Space>`                                        | Scroll down one page                     | [{bdg-info}`generic`](menu-generic) |
| `<scroll-page-up>`                  | {kbd}`-`                                              | Scroll up one page                       | [{bdg-info}`generic`](menu-generic) |
| `<select-first-entry>`              | {kbd}`^`                                              | Select the first entry                   | [{bdg-info}`generic`](menu-generic) |
| `<select-next-undeleted-entry>`     | {kbd}`<Right>`                                        | Select the next undeleted message        | [{bdg-info}`index`](menu-index)     |
| `<select-previous-undeleted-entry>` | {kbd}`<Left>`                                         | Select the previous undeleted message    | [{bdg-info}`index`](menu-index)     |
| `<skip-headers>`                    | {kbd}`H`                                              | Scroll to first line after the headers   |                                     |
| `<skip-quoted-text>`                | {kbd}`S`                                              | Scroll past the next quoted block        |                                     |
| `<toggle-quoted-text>`              | {kbd}`T`                                              | Show/hide quoted text                    |                                     |
| `<toggle-search-highlighting>`      | {kbd}`<Backslash>`                                    | Show/hide highlighting of search matches |                                     |

## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<bottom>`              | {bdg-warning-line}`Renamed to:` <select-last-entry>`             |
| `<buffy-list>`          | {bdg-warning-line}`Renamed to:` <show-mailboxes>`                |
| `<error-history>`       | {bdg-warning-line}`Renamed to:` <display-log>`                   |
| `<mark-as-new>`         | {bdg-warning-line}`Renamed to:` <toggle-new-flag>`               |
| `<search-toggle>`       | {bdg-warning-line}`Renamed to:` <toggle-search-highlighting>`    |
| `<skip-quoted>`         | {bdg-warning-line}`Renamed to:` <skip-quoted-text>`              |
| `<tag-message>`         | {bdg-warning-line}`Renamed to:` <toggle-tag>`                    |
| `<toggle-quoted>`       | {bdg-warning-line}`Renamed to:` <toggle-quoted-text>`            |
| `<top>`                 | {bdg-warning-line}`Renamed to:` <select-first-entry>`            |


