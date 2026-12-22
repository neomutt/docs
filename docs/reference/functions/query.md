---
title: Query Functions
description: Key bindings and functions for searching an external address book and selecting contacts in NeoMutt
keywords: neomutt, functions, query, menu, bindings, keys, address book, external query, contacts, create-alias, query-append, search results, address lookup
---

(menu-query)=
# Query Functions

The `query` menu controls the [Query Dialog](tour-query) (External Address Book).

Display results from an external address-book query.
You can search for contacts, create aliases from the results, and compose messages to selected addresses.

| Function                 | Default Keys   | Description                                                  | Inherited From                      |
|--------------------------|----------------|--------------------------------------------------------------|-------------------------------------|
| `<append-address-query>` | {kbd}`A`       | Append more contacts from an external address book           |                                     |
| `<compose-message>`      | {kbd}`m`       | Compose a new mail message to the selected contact           |                                     |
| `<create-alias>`         | {kbd}`a`       | Create an alias from the selected contact                    |                                     |
| `<limit-entries>`        | {kbd}`l`       | Show only entries matching a pattern                         | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries-reverse>` | {kbd}`O`       | Sort entries in reverse order                                | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`         | {kbd}`o`       | Sort entries                                                 | [{bdg-info}`generic`](menu-generic) |
| `<tag-pattern>`          | {kbd}`T`       | Tag entries matching a pattern                               | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tag>`           | {kbd}`<Space>` | Tag/untag the selected entry                                 | [{bdg-info}`generic`](menu-generic) |
| `<untag-pattern>`        | {kbd}`Ctrl-T`  | Untag entries matching a pattern                             | [{bdg-info}`generic`](menu-generic) |
| `<view-address-query>`   | {kbd}`Q`       | Replace the contacts with a new external address book lookup |                                     |

**Example**:

```neomuttrc
bind query l limit-entries
```

:::{seealso}
- {ref}`tour-query`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging, View)
- {ref}`howto-key-bindings`
:::

