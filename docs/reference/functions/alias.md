---
title: Alias Functions
description: Key bindings and functions for browsing, sorting, and selecting email address aliases in NeoMutt
keywords: neomutt, functions, alias, menu, bindings, keys, address book, contacts, delete-entry, sort-alias, tag-pattern, mail, email addresses
---

(menu-alias)=
# Alias Functions

The `alias` menu controls the [Alias Dialog](tour-alias) (Address Book).
It has just three functions of its own and inherits the rest from the `generic` menu.

| Function                 | Default Keys   | Description                                             | Inherited From                      |
|--------------------------|----------------|---------------------------------------------------------|-------------------------------------|
| `<compose-message>`      | {kbd}`m`       | Compose a new mail message to the selected alias        |                                     |
| `<delete-alias>`         | {kbd}`d`       | Mark the selected alias for deletion (executed on exit) |                                     |
| `<limit-entries>`        | {kbd}`l`       | Show only entries matching a pattern                    | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries-reverse>` | {kbd}`O`       | Sort entries in reverse order                           | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`         | {kbd}`o`       | Sort entries                                            | [{bdg-info}`generic`](menu-generic) |
| `<tag-pattern>`          | {kbd}`T`       | Tag entries matching a pattern                          | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tag>`           | {kbd}`<Space>` | Tag/untag the selected entry                            | [{bdg-info}`generic`](menu-generic) |
| `<undelete-alias>`       | {kbd}`u`       | Unmark the selected alias for deletion                  |                                     |
| `<untag-pattern>`        | {kbd}`Ctrl-T`  | Untag entries matching a pattern                        | [{bdg-info}`generic`](menu-generic) |

**Example**:

```neomuttrc
bind alias l limit-entries
```

:::{seealso}
- {ref}`tour-alias`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging, View)
- {ref}`howto-key-bindings`
:::

