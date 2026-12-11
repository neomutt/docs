---
title: Attach Functions
description: Key bindings and functions for viewing, saving, printing, and replying from email attachments in NeoMutt
keywords: neomutt, functions, attach, menu, bindings, keys, attachments, save-entry, view-attach, view-mailcap, pipe-message, forward-message, reply, mime
---

(menu-attach)=
# Attach Functions

View and manage the attachments of a received email.
You can save, print, pipe, delete, or open attachments, and reply or forward from this view.

| Function                       | Default Keys                                          | Description                                                                 | Inherited From                      |
|--------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------------|-------------------------------------|
| `<display-attachment-default>` | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>` | Display the attachment using built-in MIME handling or mailcap              |                                     |
| `<display-attachment-mailcap>` | {kbd}`m`                                              | Display the attachment using a mailcap entry                                |                                     |
| `<display-attachment-text>`    | {kbd}`T`                                              | Display the attachment as raw text in the pager                             |                                     |
| `<edit-content-type>`          | {kbd}`Ctrl-E`                                         | Edit the 'Content-Type:' of the current attachment                          |                                     |
| `<save-attachment>`            | {kbd}`s`                                              | Save message/attachment to a mailbox/file                                   |                                     |
| `<delete-attachment>`          | {kbd}`d`                                              | Mark the current attachment for deletion (executed on mailbox exit or sync) |                                     |
| `<undelete-attachment>`        | {kbd}`u`                                              | Unmark the current attachment for deletion                                  |                                     |
| `<pipe-entry>`                 | {kbd}`\|`                                             | Pipe the selected entry to a shell command                                  | [{bdg-info}`generic`](menu-generic) |
| `<print-entry>`                | {kbd}`p`                                              | Print the selected entry                                                    | [{bdg-info}`generic`](menu-generic) |
| `<forget-passphrase>`          | {kbd}`Ctrl-F`                                         | Wipe passphrases from memory                                                | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tree>`                | {kbd}`v`                                              | Collapse/expand the current tree                                            | [{bdg-info}`generic`](menu-generic) |
| `<display-message-headers>`    | {kbd}`h`                                              | Display the current message and toggle ignored headers                      |                                     |
| `<bounce-message>`             | {kbd}`b`                                              | Remail a message to another user                                            |                                     |
| `<extract-keys>`               | {kbd}`Ctrl-K`                                         | Extract keys/certificates from the message and add them to the store        |                                     |
| `<forward-message>`            | {kbd}`f`                                              | Forward a message with comments                                             |                                     |
| `<reply-to-all>`               | {kbd}`g`                                              | Reply to all recipients                                                     |                                     |
| `<list-reply>`                 | {kbd}`L`                                              | Reply to the mailing list                                                   |                                     |
| `<reply-to-sender>`            | {kbd}`r`                                              | Reply to a message                                                          |                                     |
| `<resend-message>`             | {kbd}`Alt-e`                                          | Use the current message as a template for a new one                         |                                     |
| `<check-traditional-pgp>`      | {kbd}`Alt-P`                                          | Check whether the email contains an inline PGP signature                    |                                     |

## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<collapse-parts>`      | {bdg-warning-line}`Renamed to:` <toggle-tree>`                   |
| `<delete-entry>`        | {bdg-warning-line}`Renamed to:` <delete-attachment>`             |
| `<display-toggle-weed>` | {bdg-warning-line}`Renamed to:` <display-message-headers>`       |
| `<edit-type>`           | {bdg-warning-line}`Renamed to:` <edit-content-type>`             |
| `<followup-message>`    | {bdg-warning-line}`Renamed to:` <nntp-followup-message>`         |
| `<forward-to-group>`    | {bdg-warning-line}`Renamed to:` <nntp-forward-to-group>`         |
| `<group-chat-reply>`    | {bdg-warning-line}`Renamed to:` <reply-to-group-chat>`           |
| `<group-reply>`         | {bdg-warning-line}`Renamed to:` <reply-to-all>`                  |
| `<pipe-message>`        | {bdg-warning-line}`Renamed to:` <pipe-entry>`                    |
| `<reply>`               | {bdg-warning-line}`Renamed to:` <reply-to-sender>`               |
| `<save-entry>`          | {bdg-warning-line}`Renamed to:` <save-attachment>`               |
| `<undelete-entry>`      | {bdg-warning-line}`Renamed to:` <undelete-attachment>`           |
| `<view-attach>`         | {bdg-warning-line}`Renamed to:` <display-attachment-default>`    |
| `<view-mailcap>`        | {bdg-warning-line}`Renamed to:` <display-attachment-mailcap>`    |
| `<view-pager>`          | {bdg-warning-line}`Renamed to:` <display-attachment-pager>`      |
| `<view-text>`           | {bdg-warning-line}`Renamed to:` <display-attachment-text>`       |

