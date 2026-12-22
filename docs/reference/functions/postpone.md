---
title: Postpone Functions
description: Key bindings and functions for selecting, deleting, and resuming postponed draft emails in NeoMutt
keywords: neomutt, functions, postpone, menu, bindings, keys, drafts, saved drafts, resume editing, delete-entry, undelete-entry, recall message
---

(menu-postpone)=
# Postpone Functions

The `postpone` menu controls the [Postponed Emails Dialog](tour-postpone) (Draft Emails)

| Function             | Default Keys | Description                                                      | Inherited From                      |
|----------------------|--------------|------------------------------------------------------------------|-------------------------------------|
| `<delete-message>`   | {kbd}`d`     | Mark the current message for deletion (executed on exit or sync) |                                     |
| `<toggle-tag>`       | {kbd}`t`     | Tag/untag the selected entry                                     | [{bdg-info}`generic`](menu-generic) |
| `<undelete-message>` | {kbd}`u`     | Unmark the current message for deletion                          |                                     |

**Example**:

```neomuttrc
bind postpone d delete-message
```

:::{seealso}
- {ref}`tour-postpone`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging)
- {ref}`howto-key-bindings`
:::

