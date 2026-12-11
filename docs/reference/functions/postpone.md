---
title: Postpone Functions
description: Key bindings and functions for selecting, deleting, and resuming postponed draft emails in NeoMutt
keywords: neomutt, functions, postpone, menu, bindings, keys, drafts, saved drafts, resume editing, delete-entry, undelete-entry, recall message
---

(menu-postpone)=
# Postpone Functions

Select from your saved draft emails to resume editing.
You can pick a previously postponed message to continue composing it.

OpPostpone OpGeneric

| Function             | Default Keys | Description                                                      | Inherited From                      |
|----------------------|--------------|------------------------------------------------------------------|-------------------------------------|
| `<toggle-tag>`       | {kbd}`t`     | Tag/untag the selected entry                                     | [{bdg-info}`generic`](menu-generic) |
| `<delete-message>`   | {kbd}`d`     | Mark the current message for deletion (executed on exit or sync) |                                     |
| `<undelete-message>` | {kbd}`u`     | Unmark the current message for deletion                          |                                     |

## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<delete-entry>`        | {bdg-warning-line}`Renamed to:` <delete-message>`                |
| `<undelete-entry>`      | {bdg-warning-line}`Renamed to:` <undelete-message>`              |

