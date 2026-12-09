---
title: Index Functions
description: Key bindings and functions for the NeoMutt index — the main email list for reading, replying, deleting, and managing messages
keywords: neomutt, functions, index, menu, bindings, keys, mail, message list, reply, forward, delete, sort, threads, tag, search, mailbox
---

(menu-index)=
# Index Functions

The main screen showing the list of emails in a mailbox.
You can read, reply, forward, delete, tag, sort, search, and manage messages.

Functions are grouped by purpose below. Where needed, a Notes column marks
entries inherited from the [{bdg-info}`generic`](menu-generic) menu and
optional `notmuch` / `autocrypt` features.

## Synonyms

- `<edit>` is a synonym for `<edit-raw-message>`
- `<modify-labels-then-hide>` is a synonym for `<modify-tags-then-hide>`
- `<modify-labels>` is a synonym for `<modify-tags>`
- `<pipe-entry>` is a synonym for `<pipe-message>`
- `<buffy-list>` is a synonym for `<mailbox-list>` and is deprecated

## Generic menu functions

| Function            | Default Keys | Description                                 | Notes                                              |
|---------------------|--------------|---------------------------------------------|----------------------------------------------------|
| `<end-cond>`        |              | End of conditional execution (noop)         | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<jump>`            |              | Jump to an index number                     | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<next-entry>`      | {kbd}`J`     | Move to the next entry                      | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<previous-entry>`  | {kbd}`K`     | Move to the previous entry                  | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<search>`          | {kbd}`/`     | Search for a regular expression             | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<search-next>`     | {kbd}`n`     | Search for next match                       | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<search-opposite>` |              | Search for next match in opposite direction | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<search-reverse>`  | {kbd}`Alt-/` | Search backwards for a regular expression   | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<select-entry>`    |              | Select the current entry                    | Inherited from [{bdg-info}`generic`](menu-generic) |
| `<tag-entry>`       | {kbd}`t`     | Tag the current entry                       | Inherited from [{bdg-info}`generic`](menu-generic) |

## Navigation and search

| Function                     | Default Keys            | Description                                |
|------------------------------|-------------------------|--------------------------------------------|
| `<next-new>`                 |                         | Jump to the next new message               |
| `<next-new-then-unread>`     | {kbd}`<Tab>`            | Jump to the next new or unread message     |
| `<next-subthread>`           | {kbd}`Alt-n`            | Jump to the next subthread                 |
| `<next-thread>`              | {kbd}`Ctrl-N`           | Jump to the next thread                    |
| `<next-undeleted>`           | {kbd}`<Down>`, {kbd}`j` | Move to the next undeleted message         |
| `<next-unread>`              |                         | Jump to the next unread message            |
| `<parent-message>`           | {kbd}`P`                | Jump to parent message in thread           |
| `<previous-new>`             |                         | Jump to the previous new message           |
| `<previous-new-then-unread>` | {kbd}`Alt-<Tab>`        | Jump to the previous new or unread message |
| `<previous-subthread>`       | {kbd}`Alt-p`            | Jump to previous subthread                 |
| `<previous-thread>`          | {kbd}`Ctrl-P`           | Jump to previous thread                    |
| `<previous-undeleted>`       | {kbd}`<Up>`, {kbd}`k`   | Move to the previous undeleted message     |
| `<previous-unread>`          |                         | Jump to the previous unread message        |
| `<root-message>`             |                         | Jump to root message in thread             |

## Viewing, editing, and export

| Function                     | Default Keys                                                          | Description                                                             |
|------------------------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------|
| `<copy-message>`             | {kbd}`C`                                                              | Copy a message to a file/mailbox                                        |
| `<decode-copy>`              | {kbd}`Alt-C`                                                          | Make decoded (text/plain) copy                                          |
| `<decode-save>`              | {kbd}`Alt-s`                                                          | Make decoded copy (text/plain) and delete                               |
| `<decrypt-copy>`             |                                                                       | Make decrypted copy                                                     |
| `<decrypt-save>`             |                                                                       | Make decrypted copy and delete                                          |
| `<display-address>`          | {kbd}`@`                                                              | Display full address of sender                                          |
| `<display-message>`          | {kbd}`<Enter>`, {kbd}`<KeypadEnter>`, {kbd}`<Return>`, {kbd}`<Space>` | Display a message                                                       |
| `<display-toggle-weed>`      | {kbd}`h`                                                              | Display message and toggle header weeding                               |
| `<edit>`                     |                                                                       | Edit the raw message (edit and edit-raw-message are synonyms)           |
| `<edit-or-view-raw-message>` | {kbd}`e`                                                              | Edit the raw message if the mailbox is not read-only, otherwise view it |
| `<edit-raw-message>`         |                                                                       | Edit the raw message (edit and edit-raw-message are synonyms)           |
| `<edit-type>`                | {kbd}`Ctrl-E`                                                         | Edit attachment content type                                            |
| `<pipe-entry>`               |                                                                       | Pipe message/attachment to a shell command                              |
| `<pipe-message>`             | {kbd}`\|`                                                             | Pipe message/attachment to a shell command                              |
| `<print-message>`            | {kbd}`p`                                                              | Print the current entry                                                 |
| `<save-message>`             | {kbd}`s`                                                              | Save message/attachment to a mailbox/file                               |
| `<view-attachments>`         | {kbd}`v`                                                              | Show MIME attachments                                                   |
| `<view-raw-message>`         |                                                                       | Show the raw message                                                    |

## Compose, reply, and posting

| Function              | Default Keys | Description                                         |
|-----------------------|--------------|-----------------------------------------------------|
| `<bounce-message>`    | {kbd}`b`     | Remail a message to another user                    |
| `<compose-to-sender>` |              | Compose new message to the current message sender   |
| `<followup-message>`  |              | Followup to newsgroup                               |
| `<forward-message>`   | {kbd}`f`     | Forward a message with comments                     |
| `<forward-to-group>`  |              | Forward to newsgroup                                |
| `<group-chat-reply>`  |              | Reply to all recipients preserving To/Cc            |
| `<group-reply>`       | {kbd}`g`     | Reply to all recipients                             |
| `<list-reply>`        | {kbd}`L`     | Reply to specified mailing list                     |
| `<list-subscribe>`    |              | Subscribe to a mailing list                         |
| `<list-unsubscribe>`  |              | Unsubscribe from a mailing list                     |
| `<mail>`              | {kbd}`m`     | Compose a new mail message                          |
| `<post-message>`      |              | Post message to newsgroup                           |
| `<recall-message>`    | {kbd}`R`     | Recall a postponed message                          |
| `<reply>`             | {kbd}`r`     | Reply to a message                                  |
| `<resend-message>`    | {kbd}`Alt-e` | Use the current message as a template for a new one |

## Flags, labels, and tags

| Function                    | Default Keys  | Description                                      |
|-----------------------------|---------------|--------------------------------------------------|
| `<clear-flag>`              | {kbd}`W`      | Clear a status flag from a message               |
| `<edit-label>`              | {kbd}`Y`      | Add, change, or delete a message's label         |
| `<flag-message>`            | {kbd}`F`      | Toggle a message's 'important' flag              |
| `<mark-message>`            | {kbd}`~`      | Create a hotkey macro for the current message    |
| `<modify-labels>`           |               | Modify (notmuch/imap) tags                       |
| `<modify-labels-then-hide>` |               | Modify (notmuch/imap) tags and then hide message |
| `<modify-tags>`             |               | Modify (notmuch/imap) tags                       |
| `<modify-tags-then-hide>`   |               | Modify (notmuch/imap) tags and then hide message |
| `<read-subthread>`          | {kbd}`Alt-r`  | Mark the current subthread as read               |
| `<read-thread>`             | {kbd}`Ctrl-R` | Mark the current thread as read                  |
| `<set-flag>`                | {kbd}`w`      | Set a status flag on a message                   |
| `<tag-pattern>`             | {kbd}`T`      | Tag non-hidden messages matching a pattern       |
| `<tag-subthread>`           |               | Tag the current subthread                        |
| `<tag-thread>`              | {kbd}`Alt-t`  | Tag the current thread                           |
| `<toggle-new>`              | {kbd}`N`      | Toggle a message's 'new' flag                    |
| `<toggle-read>`             |               | Toggle view of read messages                     |
| `<untag-pattern>`           | {kbd}`Ctrl-T` | Untag non-hidden messages matching a pattern     |

## Delete and restore

| Function               | Default Keys  | Description                                           |
|------------------------|---------------|-------------------------------------------------------|
| `<delete-message>`     | {kbd}`d`      | Delete the current entry                              |
| `<delete-pattern>`     | {kbd}`D`      | Delete non-hidden messages matching a pattern         |
| `<delete-subthread>`   | {kbd}`Alt-d`  | Delete all messages in subthread                      |
| `<delete-thread>`      | {kbd}`Ctrl-D` | Delete all messages in thread                         |
| `<purge-message>`      |               | Delete the current entry, bypassing the trash folder  |
| `<purge-thread>`       |               | Delete the current thread, bypassing the trash folder |
| `<quasi-delete>`       |               | Delete from NeoMutt, don't touch on disk              |
| `<undelete-message>`   | {kbd}`u`      | Undelete the current entry                            |
| `<undelete-pattern>`   | {kbd}`U`      | Undelete non-hidden messages matching a pattern       |
| `<undelete-subthread>` | {kbd}`Alt-u`  | Undelete all messages in subthread                    |
| `<undelete-thread>`    | {kbd}`Ctrl-U` | Undelete all messages in thread                       |

## Thread functions

| Function                 | Default Keys | Description                                   | Notes              |
|--------------------------|--------------|-----------------------------------------------|--------------------|
| `<break-thread>`         | {kbd}`#`     | Break the thread in two                       |                    |
| `<close-all-threads>`    |              | Collapse all threads                          |                    |
| `<close-thread>`         |              | Collapse current thread                       |                    |
| `<collapse-all>`         | {kbd}`Alt-V` | Collapse/uncollapse all threads               |                    |
| `<collapse-thread>`      | {kbd}`Alt-v` | Collapse/uncollapse current thread            |                    |
| `<entire-thread>`        |              | Read entire thread of the current message     | Requires `notmuch` |
| `<get-children>`         |              | Get all children of the current message       |                    |
| `<get-message>`          |              | Get message with Message-ID                   |                    |
| `<get-parent>`           |              | Get parent of the current message             |                    |
| `<limit-current-thread>` |              | Limit view to current thread                  |                    |
| `<link-threads>`         | {kbd}`&`     | Link tagged message to the current one        |                    |
| `<open-all-threads>`     |              | Uncollapse all threads                        |                    |
| `<open-thread>`          |              | Uncollapse current thread                     |                    |
| `<reconstruct-thread>`   |              | Reconstruct thread containing current message |                    |

## Mailbox, folder, and server management

| Function                        | Default Keys | Description                                      | Notes                                 |
|---------------------------------|--------------|--------------------------------------------------|---------------------------------------|
| `<catchup>`                     |              | Mark all articles in newsgroup as read           |                                       |
| `<change-folder>`               | {kbd}`c`     | Open a different folder                          |                                       |
| `<change-folder-readonly>`      | {kbd}`Alt-c` | Open a different folder in read only mode        |                                       |
| `<change-newsgroup>`            | {kbd}`i`     | Open a different newsgroup                       |                                       |
| `<change-newsgroup-readonly>`   | {kbd}`Alt-i` | Open a different newsgroup in read only mode     |                                       |
| `<change-vfolder>`              |              | Open a different virtual folder                  | Requires `notmuch`                    |
| `<exit>`                        | {kbd}`x`     | Exit this menu                                   |                                       |
| `<fetch-mail>`                  | {kbd}`G`     | Retrieve mail from POP server                    |                                       |
| `<imap-fetch-mail>`             |              | Force retrieval of mail from IMAP server         |                                       |
| `<imap-logout-all>`             |              | Logout from all IMAP servers                     |                                       |
| `<limit>`                       | {kbd}`l`     | Show only messages matching a pattern            |                                       |
| `<mailbox-list>`                | {kbd}`.`     | List mailboxes with new mail                     |                                       |
| `<next-unread-mailbox>`         |              | Open next mailbox with new mail                  |                                       |
| `<previous-unread-mailbox>`     |              | Open previous mailbox with new mail              |                                       |
| `<quit>`                        | {kbd}`q`     | Save changes to mailbox and quit                 |                                       |
| `<show-limit>`                  | {kbd}`Alt-l` | Show currently active limit pattern              |                                       |
| `<sort-mailbox>`                | {kbd}`o`     | Sort messages                                    |                                       |
| `<sort-reverse>`                | {kbd}`O`     | Sort messages in reverse order                   |                                       |
| `<sync-mailbox>`                | {kbd}`$`     | Save changes to mailbox                          |                                       |
| `<toggle-write>`                | {kbd}`%`     | Toggle whether the mailbox will be rewritten     |                                       |
| `<vfolder-from-query>`          |              | Generate virtual folder from query               | Requires `notmuch`                    |
| `<vfolder-from-query-readonly>` |              | Generate a read-only virtual folder from query   | Requires `notmuch`                    |
| `<vfolder-window-backward>`     |              | Shifts virtual folder time window backwards      | Requires `notmuch`                    |
| `<vfolder-window-forward>`      |              | Shifts virtual folder time window forwards       | Requires `notmuch`                    |
| `<vfolder-window-reset>`        |              | Resets virtual folder time window to the present | Requires `notmuch`                    |
| `<buffy-list>`                  |              | List mailboxes with new mail                     | Deprecated alias for `<mailbox-list>` |

## Address book and crypto

| Function                  | Default Keys  | Description                           | Notes                |
|---------------------------|---------------|---------------------------------------|----------------------|
| `<alias-dialog>`          |               | Open the aliases dialog               |                      |
| `<autocrypt-acct-menu>`   | {kbd}`A`      | Manage autocrypt accounts             | Requires `autocrypt` |
| `<create-alias>`          | {kbd}`a`      | Create an alias from a message sender |                      |
| `<check-traditional-pgp>` | {kbd}`Alt-P`  | Check for classic PGP                 |                      |
| `<extract-keys>`          | {kbd}`Ctrl-K` | Extract supported public keys         |                      |
| `<forget-passphrase>`     | {kbd}`Ctrl-F` | Wipe passphrases from memory          |                      |
| `<mail-key>`              | {kbd}`Alt-k`  | Mail a PGP public key                 |                      |
| `<query>`                 | {kbd}`Q`      | Query external program for addresses  |                      |
