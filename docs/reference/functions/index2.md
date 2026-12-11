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

The Index menu combines its own functions with 'generic' menu functions that have default keys.
The 'sidebar' menu currently has no default key bindings, so it contributes no rows here.

## Dialog controls and diagnostics


The [generic](menu-generic) menu supplies the shared exit and quit functions.
The other entries expose diagnostics and passphrase controls.

| Function              | Default Keys  | Description                    | Inherited From                      |
|-----------------------|---------------|--------------------------------|-------------------------------------|
| `<display-log>`       | {kbd}`M`      | Display log and debug messages | [{bdg-info}`generic`](menu-generic) |
| `<exit>`              | {kbd}`x`      | Exit a menu                    | [{bdg-info}`generic`](menu-generic) |
| `<forget-passphrase>` | {kbd}`Ctrl-F` | Wipe passphrases from memory   | [{bdg-info}`generic`](menu-generic) |
| `<quit>`              | {kbd}`q`      | Save changes and quit          | [{bdg-info}`generic`](menu-generic) |

## Entry navigation

The [generic](menu-generic) menu supplies the common next/previous entry functions.
Index functions move among messages by new, unread, or undeleted status.

| Function                                | Default Keys            | Description                               | Inherited From                      |
|-----------------------------------------|-------------------------|-------------------------------------------|-------------------------------------|
| `<select-next-entry>`                   | {kbd}`J`                | Select the next entry                     | [{bdg-info}`generic`](menu-generic) |
| `<select-next-new-entry>`               |                         | Select the next new message               |                                     |
| `<select-next-new-or-unread-entry>`     | {kbd}`<Tab>`            | Select the next new or unread message     |                                     |
| `<select-next-undeleted-entry>`         | {kbd}`<Down>`, {kbd}`j` | Select the next undeleted message         |                                     |
| `<select-next-unread-entry>`            |                         | Select the next unread message            |                                     |
| `<select-previous-entry>`               | {kbd}`K`                | Select the previous entry                 | [{bdg-info}`generic`](menu-generic) |
| `<select-previous-new-entry>`           |                         | Select the previous new message           |                                     |
| `<select-previous-new-or-unread-entry>` | {kbd}`Alt-<Tab>`        | Select the previous new or unread message |                                     |
| `<select-previous-undeleted-entry>`     | {kbd}`<Up>`, {kbd}`k`   | Select the previous undeleted message     |                                     |
| `<select-previous-unread-entry>`        |                         | Select the previous unread message        |                                     |

## Thread navigation and structure

The [generic](menu-generic) menu provides tree navigation and folding.
Index and NNTP functions operate on message-thread structure and read state.

| Function                     | Default Keys  | Description                                              | Inherited From                      |
|------------------------------|---------------|----------------------------------------------------------|-------------------------------------|
| `<break-thread>`             | {kbd}`#`      | Break the thread in two, at the current message          |                                     |
| `<link-threads>`             | {kbd}`&`      | Make the tagged messages children of the current message |                                     |
| `<mark-subthread-read>`      | {kbd}`Alt-r`  | Mark the current subthread as read                       |                                     |
| `<mark-thread-read>`         | {kbd}`Ctrl-R` | Mark the current thread as read                          |                                     |
| `<nntp-get-children>`        |               | Get all children of the current message                  |                                     |
| `<nntp-get-parent>`          |               | Get parent of the current message                        |                                     |
| `<nntp-reconstruct-thread>`  |               | Reconstruct thread containing current message            |                                     |
| `<select-next-subtree>`      | {kbd}`Alt-n`  | Select the next subtree                                  | [{bdg-info}`generic`](menu-generic) |
| `<select-next-tree>`         | {kbd}`Ctrl-N` | Select the next tree                                     | [{bdg-info}`generic`](menu-generic) |
| `<select-previous-subtree>`  | {kbd}`Alt-p`  | Select the previous subtree                              | [{bdg-info}`generic`](menu-generic) |
| `<select-previous-tree>`     | {kbd}`Ctrl-P` | Select the previous tree                                 | [{bdg-info}`generic`](menu-generic) |
| `<select-tree-parent-entry>` | {kbd}`P`      | Select the parent entry in the tree                      | [{bdg-info}`generic`](menu-generic) |
| `<toggle-all-trees>`         | {kbd}`Alt-V`  | Collapse/expand all trees                                | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tag-tree>`          | {kbd}`Alt-t`  | Tag/untag the current tree                               | [{bdg-info}`generic`](menu-generic) |
| `<toggle-tree>`              | {kbd}`Alt-v`  | Collapse/expand the current tree                         | [{bdg-info}`generic`](menu-generic) |

## Filtering and sorting

The [generic](menu-generic) menu provides the shared limit and sort functions.
Index-specific functions filter by thread or hide read messages.

| Function                 | Default Keys | Description                                         | Inherited From                      |
|--------------------------|--------------|-----------------------------------------------------|-------------------------------------|
| `<limit-entries>`        | {kbd}`l`     | Show only entries matching a pattern                | [{bdg-info}`generic`](menu-generic) |
| `<limit-thread>`         |              | Show only messages belonging to the current thread  |                                     |
| `<show-limit>`           | {kbd}`Alt-l` | Show the currently active limit pattern             | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`         | {kbd}`o`     | Sort entries                                        | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries-reverse>` | {kbd}`O`     | Sort entries in reverse order                       | [{bdg-info}`generic`](menu-generic) |
| `<toggle-read-messages>` |              | Show/hide read messages (adjusts the limit pattern) |                                     |

## Tags, labels, and flags

The [generic](menu-generic) menu supplies pattern-based tagging.
These functions manage message tags, labels, and status flags.

| Function                  | Default Keys  | Description                                                 | Inherited From                      |
|---------------------------|---------------|-------------------------------------------------------------|-------------------------------------|
| `<edit-tags>`             |               | Edit tags (IMAP and Notmuch only)                           |                                     |
| `<edit-tags-then-hide>`   |               | Edit tags and then hide the message (IMAP and Notmuch only) |                                     |
| `<edit-x-label>`          | {kbd}`Y`      | Edit labels (the 'X-Label:' header)                         |                                     |
| `<set-flag>`              | {kbd}`w`      | Set a message flag, e.g. important, new, replied            |                                     |
| `<tag-pattern>`           | {kbd}`T`      | Tag entries matching a pattern                              | [{bdg-info}`generic`](menu-generic) |
| `<toggle-important-flag>` | {kbd}`F`      | Toggle the 'important' flag of the current message          |                                     |
| `<toggle-new-flag>`       | {kbd}`N`      | Toggle the 'new' flag of the current message                |                                     |
| `<unset-flag>`            | {kbd}`W`      | Unset a message flag, e.g. important, new, replied          |                                     |
| `<untag-pattern>`         | {kbd}`Ctrl-T` | Untag entries matching a pattern                            | [{bdg-info}`generic`](menu-generic) |

## Message content and attachments

These functions display or inspect message content;
The [generic](menu-generic) menu also provides the shared pipe and print actions.

| Function                      | Default Keys                                                          | Description                                            | Inherited From                      |
|-------------------------------|-----------------------------------------------------------------------|--------------------------------------------------------|-------------------------------------|
| `<display-message>`           | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>`, {kbd}`<Space>` | Display the current message                            |                                     |
| `<display-message-headers>`   | {kbd}`h`                                                              | Display the current message and toggle ignored headers |                                     |
| `<edit-content-type>`         | {kbd}`Ctrl-E`                                                         | Edit the 'Content-Type:' of the current attachment     |                                     |
| `<edit-raw-message>`          | {kbd}`e`                                                              | Edit the raw message                                   |                                     |
| `<edit-raw-message-readonly>` |                                                                       | Open the raw message read-only in an editor            |                                     |
| `<pipe-entry>`                | {kbd}`\|`                                                             | Pipe the selected entry to a shell command             | [{bdg-info}`generic`](menu-generic) |
| `<print-entry>`               | {kbd}`p`                                                              | Print the selected entry                               | [{bdg-info}`generic`](menu-generic) |
| `<show-sender-address>`       | {kbd}`@`                                                              | Show the address of the sender                         |                                     |
| `<view-attachments>`          | {kbd}`v`                                                              | List the attachments of the current message            |                                     |

## Copying and moving messages

Copy or move the current message, including decoded or decrypted variants.

| Function                   | Default Keys | Description                                             |
|----------------------------|--------------|---------------------------------------------------------|
| `<copy-message>`           | {kbd}`C`     | Copy the message to a mailbox/file                      |
| `<copy-message-decoded>`   | {kbd}`Alt-C` | Copy the decoded (text/plain) message to a mailbox/file |
| `<copy-message-decrypted>` |              | Copy the decrypted message to a mailbox/file            |
| `<move-message>`           | {kbd}`s`     | Move the message to a mailbox/file                      |
| `<move-message-decoded>`   | {kbd}`Alt-s` | Move the decoded (text/plain) message to a mailbox/file |
| `<move-message-decrypted>` |              | Move the decrypted message to a mailbox/file            |

## Message deletion and mailbox sync

Mark messages for deletion or hiding, reverse those marks, or commit pending mailbox changes.

| Function               | Default Keys  | Description                                                                                                     |
|------------------------|---------------|-----------------------------------------------------------------------------------------------------------------|
| `<delete-message>`     | {kbd}`d`      | Mark the current message for deletion (executed on exit or sync)                                                |
| `<delete-pattern>`     | {kbd}`D`      | Mark non-hidden messages matching a pattern for deletion (executed on exit or sync)                             |
| `<delete-subthread>`   | {kbd}`Alt-d`  | Mark all messages in the current subthread for deletion (executed on exit or sync                               |
| `<delete-thread>`      | {kbd}`Ctrl-D` | Mark all messages in the current thread for deletion (executed on exit or sync)                                 |
| `<hide-message>`       |               | Mark the current message for hiding (executed on mailbox sync)                                                  |
| `<purge-message>`      |               | Mark the current message for deletion bypassing the trash mailbox (executed on exit or sync)                    |
| `<purge-pattern>`      |               | Mark non-hidden messages matching a pattern for deletion bypassing the trash mailbox (executed on exit or sync) |
| `<purge-subthread>`    |               | Mark all messages in the current subthread for deletion bypassing the trash mailbox (executed on exit or sync)  |
| `<purge-thread>`       |               | Mark all messages in the current thread for deletion bypassing the trash mailbox (executed on exit or sync)     |
| `<sync-mailbox>`       | {kbd}`$`      | Commit pending changes to the mailbox, e.g. perform deletions                                                   |
| `<undelete-message>`   | {kbd}`u`      | Unmark the current message for deletion                                                                         |
| `<undelete-pattern>`   | {kbd}`U`      | Unmark non-hidden messages matching a pattern for deletion                                                      |
| `<undelete-subthread>` | {kbd}`Alt-u`  | Unmark all messages in the current subthread for deletion                                                       |
| `<undelete-thread>`    | {kbd}`Ctrl-U` | Unmark all messages in the current thread for deletion                                                          |

## Composing and responding

Compose, recall, resend, or respond to messages and newsgroup posts.

| Function                  | Default Keys | Description                                         |
|---------------------------|--------------|-----------------------------------------------------|
| `<bounce-message>`        | {kbd}`b`     | Remail a message to another user                    |
| `<compose-message>`       | {kbd}`m`     | Compose a new mail message                          |
| `<compose-to-sender>`     |              | Compose new message to the current message sender   |
| `<create-message-hotkey>` | {kbd}`~`     | Create a hotkey macro for the current message       |
| `<forward-message>`       | {kbd}`f`     | Forward a message with comments                     |
| `<list-reply>`            | {kbd}`L`     | Reply to the mailing list                           |
| `<nntp-followup-message>` |              | Followup to newsgroup                               |
| `<nntp-forward-to-group>` |              | Forward to newsgroup                                |
| `<nntp-post-message>`     |              | Post message to newsgroup                           |
| `<recall-draft-message>`  | {kbd}`R`     | Recall a postponed message                          |
| `<reply-to-all>`          | {kbd}`g`     | Reply to all recipients                             |
| `<reply-to-group-chat>`   |              | Reply to all recipients preserving 'To:' and 'Cc:'  |
| `<reply-to-sender>`       | {kbd}`r`     | Reply to a message                                  |
| `<resend-message>`        | {kbd}`Alt-e` | Use the current message as a template for a new one |
| `<send-pgp-key>`          | {kbd}`Alt-k` | Mail a PGP public key                               |

## Mailboxes and protocol operations

Browse or switch mailboxes and newsgroups, inspect mailbox lists, and control IMAP, POP, or NNTP retrieval.

| Function                           | Default Keys | Description                                  |
|------------------------------------|--------------|----------------------------------------------|
| `<browse-mailboxes>`               | {kbd}`y`     | Browse mailboxes                             |
| `<browse-mailboxes-readonly>`      |              | Browse mailboxes in read only mode           |
| `<change-folder>`                  | {kbd}`c`     | Open a different mailbox                     |
| `<change-folder-readonly>`         | {kbd}`Alt-c` | Open a different mailbox in read only mode   |
| `<change-newsgroup>`               | {kbd}`i`     | Open a different newsgroup                   |
| `<change-newsgroup-readonly>`      | {kbd}`Alt-i` | Open a different newsgroup in read only mode |
| `<imap-fetch-mail>`                |              | Force retrieval of mail from IMAP server     |
| `<imap-logout-all>`                |              | Logout from all IMAP servers                 |
| `<nntp-get-message>`               |              | Get message with 'Message-ID:'               |
| `<nntp-mark-newsgroup-read>`       |              | Mark all articles in newsgroup as read       |
| `<pop-fetch-mail>`                 | {kbd}`G`     | Retrieve mail from POP server                |
| `<select-next-unread-mailbox>`     |              | Open next mailbox with new mail              |
| `<select-previous-unread-mailbox>` |              | Open previous mailbox with new mail          |
| `<show-mailboxes>`                 | {kbd}`.`     | Show list of mailboxes with new mail         |
| `<toggle-mailbox-readonly>`        | {kbd}`%`     | Toggle whether the mailbox will be rewritten |

## Contacts, mailing lists, and cryptography

Look up or manage contacts and mailing-list actions, and inspect or extract cryptographic keys.

| Function                    | Default Keys  | Description                                                          | Notes                |
|-----------------------------|---------------|----------------------------------------------------------------------|----------------------|
| `<check-traditional-pgp>`   | {kbd}`Alt-P`  | Check whether the email contains an inline PGP signature             |                      |
| `<create-alias>`            | {kbd}`a`      | Create an alias from the message sender                              |                      |
| `<extract-keys>`            | {kbd}`Ctrl-K` | Extract keys/certificates from the message and add them to the store |                      |
| `<list-subscribe>`          |               | Subscribe to the mailing list                                        |                      |
| `<list-unsubscribe>`        |               | Unsubscribe from the mailing list                                    |                      |
| `<view-address-query>`      | {kbd}`Q`      | Look up contacts in an external address book                         |                      |
| `<view-aliases>`            |               | Look up aliases in the (built-in) address book                       | Requires `autocrypt` |
| `<view-autocrypt-accounts>` | {kbd}`A`      | Manage Autocrypt accounts                                            |                      |
| `<view-list-actions>`       | {kbd}`Alt-L`  | Perform a mailing list action                                        |                      |

## Notmuch virtual folders

These functions are available with Notmuch and manage query-based virtual folders and their time windows.

| Function                               | Default Keys | Description                                                | Notes              |
|----------------------------------------|--------------|------------------------------------------------------------|--------------------|
| `<fetch-entire-thread>`                |              | Read entire thread of the current message                  | Requires `notmuch` |
| `<vfolder-create-from-query>`          |              | Generate a virtual folder from a query                     | Requires `notmuch` |
| `<vfolder-create-from-query-readonly>` |              | Generate a read-only virtual folder from a query           | Requires `notmuch` |
| `<vfolder-reset-window>`               |              | Reset the time window of the virtual folder to the present | Requires `notmuch` |
| `<vfolder-shift-window-back>`          |              | Shift the time window of the virtual folder backwards      | Requires `notmuch` |
| `<vfolder-shift-window-forward>`       |              | Shift the time window of the virtual folder forwards       | Requires `notmuch` |

## Deprecated Names

| Old Name                        | Use this instead                                                       |
|---------------------------------|------------------------------------------------------------------------|
| `<alias-dialog>`                | {bdg-warning-line}`Renamed to:` <view-aliases>`                        |
| `<autocrypt-acct-menu>`         | {bdg-warning-line}`Renamed to:` <view-autocrypt-accounts>`             |
| `<buffy-list>`                  | {bdg-warning-line}`Renamed to:` <show-mailboxes>`                      |
| `<catchup>`                     | {bdg-warning-line}`Renamed to:` <nntp-mark-newsgroup-read>`            |
| `<change-vfolder>`              | DROP                                                                   |
| `<clear-flag>`                  | {bdg-warning-line}`Renamed to:` <unset-flag>`                          |
| `<close-all-threads>`           | {bdg-warning-line}`Renamed to:` <fold-all-trees>`                      |
| `<close-thread>`                | {bdg-warning-line}`Renamed to:` <fold-tree>`                           |
| `<collapse-all>`                | {bdg-warning-line}`Renamed to:` <toggle-all-trees>`                    |
| `<collapse-thread>`             | {bdg-warning-line}`Renamed to:` <toggle-tree>`                         |
| `<decode-copy>`                 | {bdg-warning-line}`Renamed to:` <copy-message-decoded>`                |
| `<decode-save>`                 | {bdg-warning-line}`Renamed to:` <move-message-decoded>`                |
| `<decrypt-copy>`                | {bdg-warning-line}`Renamed to:` <copy-message-decrypted>`              |
| `<decrypt-save>`                | {bdg-warning-line}`Renamed to:` <move-message-decrypted>`              |
| `<display-address>`             | {bdg-warning-line}`Renamed to:` <show-sender-address>`                 |
| `<display-toggle-weed>`         | {bdg-warning-line}`Renamed to:` <display-message-headers>`             |
| `<edit-label>`                  | {bdg-warning-line}`Renamed to:` <edit-x-label>`                        |
| `<edit-or-view-raw-message>`    | {bdg-warning-line}`Renamed to:` <edit-raw-message>`                    |
| `<edit-type>`                   | {bdg-warning-line}`Renamed to:` <edit-content-type>`                   |
| `<edit>`                        | {bdg-warning-line}`Renamed to:` <edit-raw-message>`                    |
| `<entire-thread>`               | {bdg-warning-line}`Renamed to:` <fetch-entire-thread>`                 |
| `<fetch-mail>`                  | {bdg-warning-line}`Renamed to:` <pop-fetch-mail>`                      |
| `<flag-message>`                | {bdg-warning-line}`Renamed to:` <toggle-important-flag>`               |
| `<followup-message>`            | {bdg-warning-line}`Renamed to:` <nntp-followup-message>`               |
| `<forward-to-group>`            | {bdg-warning-line}`Renamed to:` <nntp-forward-to-group>`               |
| `<get-children>`                | {bdg-warning-line}`Renamed to:` <nntp-get-children>`                   |
| `<get-message>`                 | {bdg-warning-line}`Renamed to:` <nntp-get-message>`                    |
| `<get-parent>`                  | {bdg-warning-line}`Renamed to:` <nntp-get-parent>`                     |
| `<group-chat-reply>`            | {bdg-warning-line}`Renamed to:` <reply-to-group-chat>`                 |
| `<group-reply>`                 | {bdg-warning-line}`Renamed to:` <reply-to-all>`                        |
| `<limit-current-thread>`        | {bdg-warning-line}`Renamed to:` <limit-thread>`                        |
| `<limit>`                       | {bdg-warning-line}`Renamed to:` <limit-entries>`                       |
| `<list-action>`                 | {bdg-warning-line}`Renamed to:` <view-list-actions>`                   |
| `<mail-key>`                    | {bdg-warning-line}`Renamed to:` <send-pgp-key>`                        |
| `<mail>`                        | {bdg-warning-line}`Renamed to:` <compose-message>`                     |
| `<mailbox-list>`                | {bdg-warning-line}`Renamed to:` <show-mailboxes>`                      |
| `<mark-message>`                | {bdg-warning-line}`Renamed to:` <create-message-hotkey>`               |
| `<modify-labels-then-hide>`     | {bdg-warning-line}`Renamed to:` <edit-tags-then-hide>`                 |
| `<modify-labels>`               | {bdg-warning-line}`Renamed to:` <edit-tags>`                           |
| `<modify-tags-then-hide>`       | {bdg-warning-line}`Renamed to:` <edit-tags-then-hide>`                 |
| `<modify-tags>`                 | {bdg-warning-line}`Renamed to:` <edit-tags>`                           |
| `<next-new-then-unread>`        | {bdg-warning-line}`Renamed to:` <select-next-new-or-unread-entry>`     |
| `<next-new>`                    | {bdg-warning-line}`Renamed to:` <select-next-new-entry>`               |
| `<next-subthread>`              | {bdg-warning-line}`Renamed to:` <select-next-subtree>`                 |
| `<next-thread>`                 | {bdg-warning-line}`Renamed to:` <select-next-tree>`                    |
| `<next-undeleted>`              | {bdg-warning-line}`Renamed to:` <select-next-undeleted-entry>`         |
| `<next-unread-mailbox>`         | {bdg-warning-line}`Renamed to:` <select-next-unread-mailbox>`          |
| `<next-unread>`                 | {bdg-warning-line}`Renamed to:` <select-next-unread-entry>`            |
| `<open-all-threads>`            | {bdg-warning-line}`Renamed to:` <unfold-all-trees>`                    |
| `<open-thread>`                 | {bdg-warning-line}`Renamed to:` <unfold-tree>`                         |
| `<parent-message>`              | {bdg-warning-line}`Renamed to:` <select-tree-parent-entry>`            |
| `<pipe-message>`                | {bdg-warning-line}`Renamed to:` <pipe-entry>`                          |
| `<post-message>`                | {bdg-warning-line}`Renamed to:` <nntp-post-message>`                   |
| `<previous-new-then-unread>`    | {bdg-warning-line}`Renamed to:` <select-previous-new-or-unread-entry>` |
| `<previous-new>`                | {bdg-warning-line}`Renamed to:` <select-previous-new-entry>`           |
| `<previous-subthread>`          | {bdg-warning-line}`Renamed to:` <select-previous-subtree>`             |
| `<previous-thread>`             | {bdg-warning-line}`Renamed to:` <select-previous-tree>`                |
| `<previous-undeleted>`          | {bdg-warning-line}`Renamed to:` <select-previous-undeleted-entry>`     |
| `<previous-unread-mailbox>`     | {bdg-warning-line}`Renamed to:` <select-previous-unread-mailbox>`      |
| `<previous-unread>`             | {bdg-warning-line}`Renamed to:` <select-previous-unread-entry>`        |
| `<print-message>`               | {bdg-warning-line}`Renamed to:` <print-entry>`                         |
| `<quasi-delete>`                | {bdg-warning-line}`Renamed to:` <hide-message>`                        |
| `<query>`                       | {bdg-warning-line}`Renamed to:` <view-address-query>`                  |
| `<read-subthread>`              | {bdg-warning-line}`Renamed to:` <mark-subthread-read>`                 |
| `<read-thread>`                 | {bdg-warning-line}`Renamed to:` <mark-thread-read>`                    |
| `<recall-message>`              | {bdg-warning-line}`Renamed to:` <recall-draft-message>`                |
| `<reconstruct-thread>`          | {bdg-warning-line}`Renamed to:` <nntp-reconstruct-thread>`             |
| `<reply-all>`                   | {bdg-warning-line}`Renamed to:` <reply-to-all>`                        |
| `<reply-group-chat>`            | {bdg-warning-line}`Renamed to:` <reply-to-group-chat>`                 |
| `<reply-sender>`                | {bdg-warning-line}`Renamed to:` <reply-to-sender>`                     |
| `<reply>`                       | {bdg-warning-line}`Renamed to:` <reply-to-sender>`                     |
| `<root-message>`                | {bdg-warning-line}`Renamed to:` <select-tree-root-entry>`              |
| `<save-message>`                | {bdg-warning-line}`Renamed to:` <move-message>`                        |
| `<select-previous-unread>`      | {bdg-warning-line}`Renamed to:` <select-previous-unread-entry>`        |
| `<sort-mailbox>`                | {bdg-warning-line}`Renamed to:` <sort-entries>`                        |
| `<sort-reverse>`                | {bdg-warning-line}`Renamed to:` <sort-entries-reverse>`                |
| `<tag-subthread>`               | {bdg-warning-line}`Renamed to:` <toggle-tag-subtree>`                  |
| `<tag-thread>`                  | {bdg-warning-line}`Renamed to:` <toggle-tag-tree>`                     |
| `<toggle-new>`                  | {bdg-warning-line}`Renamed to:` <toggle-new-flag>`                     |
| `<toggle-read>`                 | {bdg-warning-line}`Renamed to:` <toggle-read-messages>`                |
| `<toggle-write>`                | {bdg-warning-line}`Renamed to:` <toggle-mailbox-readonly>`             |
| `<vfolder-from-query-readonly>` | {bdg-warning-line}`Renamed to:` <vfolder-create-from-query-readonly>`  |
| `<vfolder-from-query>`          | {bdg-warning-line}`Renamed to:` <vfolder-create-from-query>`           |
| `<vfolder-window-backward>`     | {bdg-warning-line}`Renamed to:` <vfolder-shift-window-back>`           |
| `<vfolder-window-forward>`      | {bdg-warning-line}`Renamed to:` <vfolder-shift-window-forward>`        |
| `<vfolder-window-reset>`        | {bdg-warning-line}`Renamed to:` <vfolder-reset-window>`                |
| `<view-raw-message>`            | {bdg-warning-line}`Renamed to:` <edit-raw-message-readonly>`           |

