---
title: Attach Functions
description: Key bindings and functions for viewing, saving, printing, and replying from email attachments in NeoMutt
keywords: neomutt, functions, attach, menu, bindings, keys, attachments, save-entry, view-attach, view-mailcap, pipe-message, forward-message, reply, mime
---

(menu-attach)=
# Attach Functions

View and manage the attachments of a received email.
You can save, print, pipe, delete, or open attachments, and reply or forward from this view.

[Attach Dialog](tour-attach)

| Function                       | Default Keys                                          | Description                                                                 | Inherited From                      |
|--------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------------|-------------------------------------|
| `<bounce-message>`             | {kbd}`b`                                              | Remail a message to another user                                            |                                     |
| `<check-traditional-pgp>`      | {kbd}`Alt-P`                                          | Check whether the email contains an inline PGP signature                    |                                     |
| `<delete-attachment>`          | {kbd}`d`                                              | Mark the current attachment for deletion (executed on mailbox exit or sync) |                                     |
| `<display-attachment-default>` | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>` | Display the attachment using built-in MIME handling or mailcap              |                                     |
| `<display-attachment-mailcap>` | {kbd}`m`                                              | Display the attachment using a mailcap entry                                |                                     |
| `<display-attachment-text>`    | {kbd}`T`                                              | Display the attachment as raw text in the pager                             |                                     |
| `<display-message-headers>`    | {kbd}`h`                                              | Display the current message and toggle ignored headers                      |                                     |
| `<edit-content-type>`          | {kbd}`Ctrl-E`                                         | Edit the 'Content-Type:' of the current attachment                          |                                     |
| `<extract-keys>`               | {kbd}`Ctrl-K`                                         | Extract keys/certificates from the message and add them to the store        |                                     |
| `<forget-passphrase>`          | {kbd}`Ctrl-F`                                         | Wipe passphrases from memory                                                | [{bdg-info}`generic`](menu-generic) |
| `<forward-message>`            | {kbd}`f`                                              | Forward a message with comments                                             |                                     |
| `<list-reply>`                 | {kbd}`L`                                              | Reply to the mailing list                                                   |                                     |
| `<pipe-entry>`                 | {kbd}`\|`                                             | Pipe the selected entry to a shell command                                  | [{bdg-info}`generic`](menu-generic) |
| `<print-entry>`                | {kbd}`p`                                              | Print the selected entry                                                    | [{bdg-info}`generic`](menu-generic) |
| `<reply-to-all>`               | {kbd}`g`                                              | Reply to all recipients                                                     |                                     |
| `<reply-to-sender>`            | {kbd}`r`                                              | Reply to a message                                                          |                                     |
| `<resend-message>`             | {kbd}`Alt-e`                                          | Use the current message as a template for a new one                         |                                     |
| `<save-attachment>`            | {kbd}`s`                                              | Save message/attachment to a mailbox/file                                   |                                     |
| `<toggle-tree>`                | {kbd}`v`                                              | Collapse/expand the current tree                                            | [{bdg-info}`generic`](menu-generic) |
| `<undelete-attachment>`        | {kbd}`u`                                              | Unmark the current attachment for deletion                                  |                                     |

