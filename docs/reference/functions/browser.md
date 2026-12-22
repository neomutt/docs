---
title: Browser Functions
description: Key bindings and functions for browsing files, directories, and IMAP/NNTP mailboxes in NeoMutt
keywords: neomutt, functions, browser, menu, bindings, keys, files, directories, imap, nntp, mailbox, subscribe, change-dir, create-mailbox, toggle-mailboxes, file browser
---

(menu-browser)=
# Browser Functions

The `browser` menu controls the [Browser Dialog](tour-browser) (Mailbox / Directory viewer).
It also inherits lots of functions from the `generic` menu.

| Function                       | Default Keys   | Description                                      | Inherited From                      |
|--------------------------------|----------------|--------------------------------------------------|-------------------------------------|
| `<choose-entry>`               |                | Choose the currently selected entry              |                                     |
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
| `<limit-entries>`              | {kbd}`m`       | Show only entries matching a pattern             | [{bdg-info}`generic`](menu-generic) |
| `<nntp-mark-newsgroup-read>`   |                | Mark all articles in newsgroup as read           |                                     |
| `<nntp-mark-newsgroup-unread>` |                | Mark all articles in newsgroup as unread         |                                     |
| `<reload-active>`              |                | Load list of all newsgroups from NNTP server     |                                     |
| `<rename-mailbox>`             | {kbd}`r`       | Rename the current mailbox (IMAP only)           |                                     |
| `<show-full-path>`             | {kbd}`@`       | Show the absolute path of the current entry      |                                     |
| `<show-mailboxes>`             | {kbd}`.`       | Show list of mailboxes with new mail             |                                     |
| `<sort-entries-reverse>`       | {kbd}`O`       | Sort entries in reverse order                    | [{bdg-info}`generic`](menu-generic) |
| `<sort-entries>`               | {kbd}`o`       | Sort entries                                     | [{bdg-info}`generic`](menu-generic) |
| `<subscribe-pattern>`          |                | Subscribe to newsgroups matching a pattern       |                                     |
| `<subscribe>`                  | {kbd}`s`       | Subscribe to current mbox (IMAP/NNTP only)       |                                     |
| `<toggle-mailboxes>`           | {kbd}`<Tab>`   | Toggle whether to browse mailboxes or all files  |                                     |
| `<toggle-subscribed>`          | {kbd}`T`       | Toggle view all/subscribed mailboxes (IMAP only) |                                     |
| `<unsubscribe-pattern>`        |                | Unsubscribe from newsgroups matching a pattern   |                                     |
| `<unsubscribe>`                | {kbd}`u`       | Unsubscribe from current mbox (IMAP/NNTP only)   |                                     |

**Example**:

```neomuttrc
bind browser p goto-parent
```

:::{seealso}
- {ref}`tour-browser`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging, View)
- {ref}`howto-key-bindings`
:::

