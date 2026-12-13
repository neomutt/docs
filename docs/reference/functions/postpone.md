---
title: Postpone Functions
description: Key bindings and functions for selecting, deleting, and resuming postponed draft emails in NeoMutt
keywords: neomutt, functions, postpone, menu, bindings, keys, drafts, saved drafts, resume editing, delete-entry, undelete-entry, recall message
---

(menu-postpone)=
# Postpone Functions

[Postpone Dialog](tour-postpone)

Select from your saved draft emails to resume editing.
You can pick a previously postponed message to continue composing it.

OpPostpone OpGeneric

| Function             | Default Keys | Description                                                      | Inherited From                      |
|----------------------|--------------|------------------------------------------------------------------|-------------------------------------|
| `<delete-message>`   | {kbd}`d`     | Mark the current message for deletion (executed on exit or sync) |                                     |
| `<toggle-tag>`       | {kbd}`t`     | Tag/untag the selected entry                                     | [{bdg-info}`generic`](menu-generic) |
| `<undelete-message>` | {kbd}`u`     | Unmark the current message for deletion                          |                                     |

