---
title: Alias Functions
description: Key bindings and functions for browsing, sorting, and selecting email address aliases in NeoMutt
keywords: neomutt, functions, alias, menu, bindings, keys, address book, contacts, delete-entry, sort-alias, tag-pattern, mail, email addresses
---

(menu-alias)=
# Alias Functions

Browse and select from your saved email address aliases.
You can sort, search, delete, and compose messages to your contacts.

OpAlias OpGeneric

| Function                 | Default Keys   | Description                                             | Inherited From                      |
|--------------------------|----------------|---------------------------------------------------------|-------------------------------------|
| `<compose-message>`      | {kbd}`m`       | Compose a new mail message to the selected alias        |                                     |
| `<delete-alias>`         | {kbd}`d`       | Mark the selected alias for deletion (executed on exit) |                                     |
| `<undelete-alias>`       | {kbd}`u`       | Unmark the selected alias for deletion                  |                                     |
| `<tag-pattern>`          | {kbd}`T`       | Tag entries matching a pattern                          | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tag>`           | {kbd}`<Space>` | Tag/untag the selected entry                            | [{bdg-info}`generic`](menu-generic) |
| `<untag-pattern>`        | {kbd}`Ctrl-T`  | Untag entries matching a pattern                        | [{bdg-info}`generic`](menu-generic) |
| `<limit-entries>`        | {kbd}`l`       | Show only entries matching a pattern                    | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`         | {kbd}`o`       | Sort entries                                            | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries-reverse>` | {kbd}`O`       | Sort entries in reverse order                           | [{bdg-info}`generic`](menu-generic) |

## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<delete-entry>`        | {bdg-warning-line}`Renamed to:` <delete-alias>`                  |
| `<limit>`               | {bdg-warning-line}`Renamed to:` <limit-entries>`                 |
| `<mail>`                | {bdg-warning-line}`Renamed to:` <compose-message>`               |
| `<sort-alias-reverse>`  | {bdg-warning-line}`Renamed to:` <sort-entries-reverse>`          |
| `<sort-alias>`          | {bdg-warning-line}`Renamed to:` <sort-entries>`                  |
| `<undelete-entry>`      | {bdg-warning-line}`Renamed to:` <undelete-alias>`                |

