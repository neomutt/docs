---
title: Browser Functions
description: Key bindings and functions for browsing files, directories, and IMAP/NNTP mailboxes in NeoMutt
keywords: neomutt, functions, browser, menu, bindings, keys, files, directories, imap, nntp, mailbox, subscribe, change-dir, create-mailbox, toggle-mailboxes, file browser
---

(menu-browser)=
# Browser Functions

Browse files on disk or mailboxes on a server.
You can navigate directories, sort listings, subscribe to mailboxes, and select a mailbox to open.

| Function                       | Default Keys   | Description                                      | Inherited From                      |
|--------------------------------|----------------|--------------------------------------------------|-------------------------------------|
| `<create-mailbox>`             | {kbd}`C`       | Create a new mailbox (IMAP only)                 |                                     |
| `<delete-mailbox>`             | {kbd}`d`       | Delete the current mailbox (IMAP only)           |                                     |
| `<display-file>`               | {kbd}`<Space>` | Display the current file                         |                                     |
| `<enter-new-filename>`         | {kbd}`N`       | Enter a new filename to use                      |                                     |
| `<goto-directory>`             | {kbd}`c`       | Change the directory to a different one          |                                     |
| `<goto-folder>`                | {kbd}`=`       | Change the directory to '$folder'                |                                     |
| `<goto-home>`                  |                | Change the directory to the home directory       |                                     |
| `<goto-parent>`                | {kbd}`p`       | Change the directory to the parent directory     |                                     |
| `<goto-root>`                  |                | Change the directory to the root directory       |                                     |
| `<goto-selected-directory>`    |                | Change the directory to the selected one         |                                     |
| `<nntp-mark-newsgroup-read>`   |                | Mark all articles in newsgroup as read           |                                     |
| `<nntp-mark-newsgroup-unread>` |                | Mark all articles in newsgroup as unread         |                                     |
| `<reload-active>`              |                | Load list of all newsgroups from NNTP server     |                                     |
| `<rename-mailbox>`             | {kbd}`r`       | Rename the current mailbox (IMAP only)           |                                     |
| `<show-full-path>`             | {kbd}`@`       | Show the absolute path of the current entry      |                                     |
| `<subscribe>`                  | {kbd}`s`       | Subscribe to current mbox (IMAP/NNTP only)       |                                     |
| `<subscribe-pattern>`          |                | Subscribe to newsgroups matching a pattern       |                                     |
| `<toggle-mailboxes>`           | {kbd}`<Tab>`   | Toggle whether to browse mailboxes or all files  |                                     |
| `<toggle-subscribed>`          | {kbd}`T`       | Toggle view all/subscribed mailboxes (IMAP only) |                                     |
| `<unsubscribe>`                | {kbd}`u`       | Unsubscribe from current mbox (IMAP/NNTP only)   |                                     |
| `<unsubscribe-pattern>`        |                | Unsubscribe from newsgroups matching a pattern   |                                     |
| `<limit-entries>`              | {kbd}`m`       | Show only entries matching a pattern             | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`               | {kbd}`o`       | Sort entries                                     | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries-reverse>`       | {kbd}`O`       | Sort entries in reverse order                    | [{bdg-info}`generic`](menu-generic) |
| `<show-mailboxes>`             | {kbd}`.`       | Show list of mailboxes with new mail             |                                     |


## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<buffy-list>`          | {bdg-warning-line}`Renamed to:` <show-mailboxes>`                |
| `<catchup>`             | {bdg-warning-line}`Renamed to:` <nntp-mark-newsgroup-read>`      |
| `<change-dir>`          | {bdg-warning-line}`Renamed to:` <goto-directory>`                |
| `<check-new>`           | {bdg-warning-line}`Renamed to:` <check-stats>`                   |
| `<descend-directory>`   | {bdg-warning-line}`Renamed to:` <goto-selected-directory>`       |
| `<display-filename>`    | {bdg-warning-line}`Renamed to:` <show-full-path>`                |
| `<enter-mask>`          | {bdg-warning-line}`Renamed to:` <limit-entries>`                 |
| `<mailbox-list>`        | {bdg-warning-line}`Renamed to:` <show-mailboxes>`                |
| `<select-new>`          | {bdg-warning-line}`Renamed to:` <enter-new-filename>`            |
| `<sort-reverse>`        | {bdg-warning-line}`Renamed to:` <sort-entries-reverse>`          |
| `<sort>`                | {bdg-warning-line}`Renamed to:` <sort-entries>`                  |
| `<uncatchup>`           | {bdg-warning-line}`Renamed to:` <nntp-mark-newsgroup-unread>`    |
| `<view-file>`           | {bdg-warning-line}`Renamed to:` <display-file>`                  |

