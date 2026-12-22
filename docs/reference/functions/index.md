---
title: Functions
description: Overview of all NeoMutt functions grouped by menu, with default key bindings and descriptions
keywords: neomutt, functions, overview, menus, bindings, keys, bind command, reference, alias, attach, compose, pager, index, sidebar, editor, generic
---

(ref-functions)=
# Functions

Functions are named actions that NeoMutt can perform.
Each function belongs to one or more menus and may have a default key binding.
Bindings can be changed with [`:bind`](cmd-bind).

---

[{bdg-info}`alias`](menu-alias)
[{bdg-info}`attach`](menu-attach)
[{bdg-info}`autocrypt`](menu-autocrypt)
[{bdg-info}`browser`](menu-browser)
[{bdg-info}`compose`](menu-compose)
[{bdg-info}`editor`](menu-editor)
[{bdg-info}`fuzzy`](menu-fuzzy)
[{bdg-info}`generic`](menu-generic)
[{bdg-info}`index`](menu-index)
[{bdg-info}`list`](menu-list)
[{bdg-info}`pager`](menu-pager)
[{bdg-info}`pgp`](menu-pgp)
[{bdg-info}`postpone`](menu-postpone)
[{bdg-info}`query`](menu-query)
[{bdg-info}`sidebar`](menu-sidebar)
[{bdg-info}`smime`](menu-smime)

---

(fn-activate-entry)=
(fn-append-address-query)=
(fn-apply-to-tagged)=
(fn-apply-to-tagged-begin)=
(fn-apply-to-tagged-end)=
(fn-attach-file)=
(fn-attach-message)=
(fn-attach-new-mime)=
(fn-attach-news-message)=
(fn-attach-pgp-key)=
## A

| Function                  | Used By                             | Description                                                                                           |
|---------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------|
| `<activate-entry>`        | [{bdg-info}`generic`](menu-generic) | Activate the selected entry                                                                           |
| `<append-address-query>`  | [{bdg-info}`query`](menu-query)     | Append more contacts from an external address book                                                    |
| `<apply-to-tagged-begin>` | [{bdg-info}`generic`](menu-generic) | Apply the next function to the tagged entries or skip to `<apply-to-tagged-end>` if nothing is tagged |
| `<apply-to-tagged-end>`   | [{bdg-info}`generic`](menu-generic) | End marker for `<apply-to-tagged-begin>`                                                              |
| `<apply-to-tagged>`       | [{bdg-info}`generic`](menu-generic) | Apply the next function to the tagged entries                                                         |
| `<attach-file>`           | [{bdg-info}`attach`](menu-attach)   | Attach files to this message                                                                          |
| `<attach-message>`        | [{bdg-info}`attach`](menu-attach)   | Attach messages to this message                                                                       |
| `<attach-new-mime>`       | [{bdg-info}`attach`](menu-attach)   | Compose new attachment using mailcap entry                                                            |
| `<attach-news-message>`   | [{bdg-info}`attach`](menu-attach)   | Attach news articles to this message                                                                  |
| `<attach-pgp-key>`        | [{bdg-info}`attach`](menu-attach)   | Attach a PGP public key                                                                               |

(fn-bounce-message)=
(fn-break-thread)=
(fn-browse-mailboxes-readonly)=
(fn-browse-mailboxes)=
## B

| Function                      | Used By                         | Description                                     |
|-------------------------------|---------------------------------|-------------------------------------------------|
| `<bounce-message>`            | [{bdg-info}`index`](menu-index) | Remail a message to another user                |
| `<break-thread>`              | [{bdg-info}`index`](menu-index) | Break the thread in two, at the current message |
| `<browse-mailboxes-readonly>` | [{bdg-info}`index`](menu-index) | Browse mailboxes in read only mode              |
| `<browse-mailboxes>`          | [{bdg-info}`index`](menu-index) | Browse mailboxes                                |

(fn-capitalize-word)=
(fn-change-mailbox-readonly)=
(fn-change-mailbox)=
(fn-change-newsgroup-readonly)=
(fn-change-newsgroup)=
(fn-change-vfolder)=
(fn-check-spelling)=
(fn-check-stats)=
(fn-choose-entry)=
(fn-complete-mailbox)=
(fn-complete-query)=
(fn-complete)=
(fn-compose-message)=
(fn-compose-to-sender)=
(fn-copy-attachment)=
(fn-copy-message-decoded)=
(fn-copy-message-decrypted)=
(fn-copy-message)=
(fn-create-account)=
(fn-create-alias)=
(fn-create-mailbox)=
(fn-create-message-hotkey)=
## C

| Function                      | Used By                                 | Description                                             |
|-------------------------------|-----------------------------------------|---------------------------------------------------------|
| `<capitalize-word>`           | [{bdg-info}`editor`](menu-editor)       | Capitalize the word in front of the cursor              |
| `<change-mailbox-readonly>`   | [{bdg-info}`index`](menu-index)         | Open a different mailbox in read only mode              |
| `<change-mailbox>`            | [{bdg-info}`index`](menu-index)         | Open a different mailbox                                |
| `<change-newsgroup-readonly>` | [{bdg-info}`index`](menu-index)         | Open a different newsgroup in read only mode            |
| `<change-newsgroup>`          | [{bdg-info}`index`](menu-index)         | Open a different newsgroup                              |
| `<change-vfolder>`            | [{bdg-info}`index`](menu-index)         | Open a different virtual folder                         |
| `<check-spelling>`            | [{bdg-info}`compose`](menu-compose)     | Check the spelling of the message                       |
| `<check-stats>`               | [{bdg-info}`generic`](menu-generic)     | Calculate message statistics for all mailboxes          |
| `<choose-entry>`              | [{bdg-info}`browser`](menu-browser)     | Choose the currently selected entry                     |
| `<complete-mailbox>`          | [{bdg-info}`editor`](menu-editor)       | Auto-complete from mailboxes with new mail              |
| `<complete-query>`            | [{bdg-info}`editor`](menu-editor)       | Auto-complete from alias query (external command)       |
| `<complete>`                  | [{bdg-info}`editor`](menu-editor)       | Auto-complete (general): aliases, mailboxes, files/dir  |
| `<compose-message>`           | [{bdg-info}`alias`](menu-alias)         | Compose a new mail message to the selected alias        |
| `<compose-message>`           | [{bdg-info}`index`](menu-index)         | Compose a new mail message                              |
| `<compose-message>`           | [{bdg-info}`query`](menu-query)         | Compose a new mail message to the selected contact      |
| `<compose-to-sender>`         | [{bdg-info}`index`](menu-index)         | Compose new message to the current message sender       |
| `<copy-attachment>`           | [{bdg-info}`attach`](menu-attach)       | Make a temporary copy of an attachment                  |
| `<copy-message-decoded>`      | [{bdg-info}`index`](menu-index)         | Copy the decoded (text/plain) message to a mailbox/file |
| `<copy-message-decrypted>`    | [{bdg-info}`index`](menu-index)         | Copy the decrypted message to a mailbox/file            |
| `<copy-message>`              | [{bdg-info}`index`](menu-index)         | Copy the message to a mailbox/file                      |
| `<create-account>`            | [{bdg-info}`autocrypt`](menu-autocrypt) | Create a new Autocrypt account                          |
| `<create-alias>`              | [{bdg-info}`index`](menu-index)         | Create an alias from the message sender                 |
| `<create-alias>`              | [{bdg-info}`query`](menu-query)         | Create an alias from the selected contact               |
| `<create-mailbox>`            | [{bdg-info}`browser`](menu-browser)     | Create a new mailbox (IMAP only)                        |
| `<create-message-hotkey>`     | [{bdg-info}`index`](menu-index)         | Create a hotkey macro for the current message           |

(fn-delete-account)=
(fn-delete-alias)=
(fn-delete-attachment)=
(fn-delete-line)=
(fn-delete-mailbox)=
(fn-delete-message)=
(fn-delete-next-char)=
(fn-delete-pattern)=
(fn-delete-prev-char)=
(fn-delete-prev-word)=
(fn-delete-subthread)=
(fn-delete-thread)=
(fn-delete-to-line-end)=
(fn-delete-to-line-start)=
(fn-delete-to-word-end)=
(fn-detach-file)=
(fn-display-attachment-default)=
(fn-display-attachment-mailcap)=
(fn-display-attachment-pager)=
(fn-display-attachment-text)=
(fn-display-details)=
(fn-display-file)=
(fn-display-help)=
(fn-display-log)=
(fn-display-message-headers)=
(fn-display-message)=
## D

| Function                       | Used By                                                     | Description                                                                         |
|--------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `<delete-account>`             | [{bdg-info}`autocrypt`](menu-autocrypt)                     | Delete the current account                                                          |
| `<delete-alias>`               | [{bdg-info}`alias`](menu-alias)                             | Mark the selected alias for deletion (executed on exit)                             |
| `<delete-attachment>`          | [{bdg-info}`attach`](menu-attach)                           | Mark the current attachment for deletion (executed on mailbox exit or sync)         |
| `<delete-line>`                | [{bdg-info}`editor`](menu-editor)                           | Delete all chars on the line                                                        |
| `<delete-mailbox>`             | [{bdg-info}`browser`](menu-browser)                         | Delete the current mailbox (IMAP only)                                              |
| `<delete-message>`             | [{bdg-info}`index`](menu-index)                             | Mark the current message for deletion (executed on exit or sync)                    |
| `<delete-next-char>`           | [{bdg-info}`editor`](menu-editor)                           | Delete the char under the cursor                                                    |
| `<delete-pattern>`             | [{bdg-info}`index`](menu-index)                             | Mark non-hidden messages matching a pattern for deletion (executed on exit or sync) |
| `<delete-prev-char>`           | [{bdg-info}`editor`](menu-editor)                           | Delete the char in front of the cursor                                              |
| `<delete-prev-word>`           | [{bdg-info}`editor`](menu-editor)                           | Delete the word in front of the cursor                                              |
| `<delete-subthread>`           | [{bdg-info}`index`](menu-index)                             | Mark all messages in the current subthread for deletion (executed on exit or sync   |
| `<delete-thread>`              | [{bdg-info}`index`](menu-index)                             | Mark all messages in the current thread for deletion (executed on exit or sync)     |
| `<delete-to-line-end>`         | [{bdg-info}`editor`](menu-editor)                           | Delete chars from the cursor to end of line                                         |
| `<delete-to-line-start>`       | [{bdg-info}`editor`](menu-editor)                           | Delete chars from the cursor to beginning the line                                  |
| `<delete-to-word-end>`         | [{bdg-info}`editor`](menu-editor)                           | Delete chars from the cursor to the end of the word                                 |
| `<detach-file>`                | [{bdg-info}`attach`](menu-attach)                           | Delete the current entry                                                            |
| `<display-attachment-default>` | [{bdg-info}`attach`](menu-attach)                           | Display the attachment using built-in MIME handling or mailcap                      |
| `<display-attachment-mailcap>` | [{bdg-info}`attach`](menu-attach)                           | Display the attachment using a mailcap entry                                        |
| `<display-attachment-pager>`   | [{bdg-info}`attach`](menu-attach)                           | Display the attachment in the pager using a 'copiousoutput' mailcap entry           |
| `<display-attachment-text>`    | [{bdg-info}`attach`](menu-attach)                           | Display the attachment as raw text in the pager                                     |
| `<display-details>`            | [{bdg-info}`pgp`](menu-pgp) [{bdg-info}`smime`](menu-smime) | Display key/certificate info                                                        |
| `<display-file>`               | [{bdg-info}`browser`](menu-browser)                         | Display the current file                                                            |
| `<display-help>`               | [{bdg-info}`generic`](menu-generic)                         | Display the help screen                                                             |
| `<display-log>`                | [{bdg-info}`generic`](menu-generic)                         | Display log and debug messages                                                      |
| `<display-message-headers>`    | [{bdg-info}`index`](menu-index)                             | Display the current message and toggle ignored headers                              |
| `<display-message>`            | [{bdg-info}`index`](menu-index)                             | Display the current message                                                         |

(fn-edit-attachment-name)=
(fn-edit-bcc)=
(fn-edit-cc)=
(fn-edit-content-description)=
(fn-edit-content-id)=
(fn-edit-content-language)=
(fn-edit-content-transfer-encoding)=
(fn-edit-content-type)=
(fn-edit-file)=
(fn-edit-followup-to)=
(fn-edit-from)=
(fn-edit-headers)=
(fn-edit-message)=
(fn-edit-mime)=
(fn-edit-newsgroups)=
(fn-edit-raw-message-readonly)=
(fn-edit-raw-message)=
(fn-edit-reply-to)=
(fn-edit-sent-mailbox)=
(fn-edit-subject)=
(fn-edit-tags-then-hide)=
(fn-edit-tags)=
(fn-edit-to)=
(fn-edit-x-comment-to)=
(fn-edit-x-label)=
(fn-enter-new-filename)=
(fn-exit)=
(fn-extract-keys)=
## E

| Function                           | Used By                             | Description                                                          |
|------------------------------------|-------------------------------------|----------------------------------------------------------------------|
| `<edit-attachment-name>`           | [{bdg-info}`attach`](menu-attach)   | Rename the current attachment; does not rename the file on disk      |
| `<edit-bcc>`                       | [{bdg-info}`compose`](menu-compose) | Edit the 'Bcc:' address list                                         |
| `<edit-cc>`                        | [{bdg-info}`compose`](menu-compose) | Edit the 'Cc:' address list                                          |
| `<edit-content-description>`       | [{bdg-info}`attach`](menu-attach)   | Edit the 'Content-Description:' of the current attachment            |
| `<edit-content-id>`                | [{bdg-info}`attach`](menu-attach)   | Edit the 'Content-ID:' of the current attachment                     |
| `<edit-content-language>`          | [{bdg-info}`attach`](menu-attach)   | Edit the 'Content-Language:' of the current attachment               |
| `<edit-content-transfer-encoding>` | [{bdg-info}`attach`](menu-attach)   | Edit the 'Content-Transfer-Encoding:' of the current attachment      |
| `<edit-content-type>`              | [{bdg-info}`attach`](menu-attach)   | Edit the 'Content-Type:' of the current attachment                   |
| `<edit-file>`                      | [{bdg-info}`compose`](menu-compose) | Edit the file to be attached                                         |
| `<edit-followup-to>`               | [{bdg-info}`compose`](menu-compose) | Edit the 'Followup-To:' newsgroups list (NNTP only)                  |
| `<edit-from>`                      | [{bdg-info}`compose`](menu-compose) | Edit the 'From:' address                                             |
| `<edit-headers>`                   | [{bdg-info}`compose`](menu-compose) | Edit this message with headers                                       |
| `<edit-message>`                   | [{bdg-info}`compose`](menu-compose) | Edit this message                                                    |
| `<edit-mime>`                      | [{bdg-info}`attach`](menu-attach)   | Edit attachment using mailcap entry                                  |
| `<edit-newsgroups>`                | [{bdg-info}`compose`](menu-compose) | Edit the newsgroups list (NNTP only)                                 |
| `<edit-raw-message-readonly>`      | [{bdg-info}`index`](menu-index)     | Open the raw message read-only in an editor                          |
| `<edit-raw-message>`               | [{bdg-info}`index`](menu-index)     | Edit the raw message                                                 |
| `<edit-reply-to>`                  | [{bdg-info}`compose`](menu-compose) | Edit the 'Reply-to:' address                                         |
| `<edit-sent-mailbox>`              | [{bdg-info}`compose`](menu-compose) | Choose the mailbox where the sent message will be saved              |
| `<edit-subject>`                   | [{bdg-info}`compose`](menu-compose) | Edit the 'Subject:' of this message                                  |
| `<edit-tags-then-hide>`            | [{bdg-info}`index`](menu-index)     | Edit tags and then hide the message (IMAP and Notmuch only)          |
| `<edit-tags>`                      | [{bdg-info}`index`](menu-index)     | Edit tags (IMAP and Notmuch only)                                    |
| `<edit-to>`                        | [{bdg-info}`compose`](menu-compose) | Edit the 'To:' address list                                          |
| `<edit-x-comment-to>`              | [{bdg-info}`compose`](menu-compose) | Edit the 'X-Comment-To:' field (NNTP only)                           |
| `<edit-x-label>`                   | [{bdg-info}`index`](menu-index)     | Edit labels (the 'X-Label:' header)                                  |
| `<enter-new-filename>`             | [{bdg-info}`browser`](menu-browser) | Enter a new filename to use                                          |
| `<exit>`                           | [{bdg-info}`generic`](menu-generic) | Exit a menu                                                          |
| `<extract-keys>`                   | [{bdg-info}`index`](menu-index)     | Extract keys/certificates from the message and add them to the store |

(fn-fetch-entire-thread)=
(fn-filter-attachment)=
(fn-fold-all-trees)=
(fn-fold-tree)=
(fn-forget-passphrase)=
(fn-forward-message)=
## F

| Function                | Used By                             | Description                               |
|-------------------------|-------------------------------------|-------------------------------------------|
| `<fetch-entire-thread>` | [{bdg-info}`index`](menu-index)     | Read entire thread of the current message |
| `<filter-attachment>`   | [{bdg-info}`attach`](menu-attach)   | Filter attachment through a shell command |
| `<fold-all-trees>`      | [{bdg-info}`generic`](menu-generic) | Collapse all trees                        |
| `<fold-tree>`           | [{bdg-info}`generic`](menu-generic) | Collapse the current tree                 |
| `<forget-passphrase>`   | [{bdg-info}`generic`](menu-generic) | Wipe passphrases from memory              |
| `<forward-message>`     | [{bdg-info}`index`](menu-index)     | Forward a message with comments           |

(fn-goto-directory)=
(fn-goto-folder)=
(fn-goto-home)=
(fn-goto-parent)=
(fn-goto-root)=
(fn-goto-selected-directory)=
(fn-group-alternatives)=
(fn-group-multilingual)=
(fn-group-related)=
## G

| Function                    | Used By                             | Description                                                  |
|-----------------------------|-------------------------------------|--------------------------------------------------------------|
| `<goto-directory>`          | [{bdg-info}`browser`](menu-browser) | Change the directory to a different one                      |
| `<goto-folder>`             | [{bdg-info}`browser`](menu-browser) | Change the directory to [`$folder`](cfg-folder)              |
| `<goto-home>`               | [{bdg-info}`browser`](menu-browser) | Change the directory to the home directory                   |
| `<goto-parent>`             | [{bdg-info}`browser`](menu-browser) | Change the directory to the parent directory                 |
| `<goto-root>`               | [{bdg-info}`browser`](menu-browser) | Change the directory to the root directory                   |
| `<goto-selected-directory>` | [{bdg-info}`browser`](menu-browser) | Change the directory to the selected one                     |
| `<group-alternatives>`      | [{bdg-info}`attach`](menu-attach)   | Group tagged attachments into a new 'multipart/alternative'  |
| `<group-multilingual>`      | [{bdg-info}`attach`](menu-attach)   | Group tagged attachments into a new 'multipart/multilingual' |
| `<group-related>`           | [{bdg-info}`attach`](menu-attach)   | Group tagged attachments into a new 'multipart/related'      |

(fn-hide-message)=
(fn-history-search)=
(fn-history-select-next-entry)=
(fn-history-select-previous-entry)=
## H

| Function                          | Used By                           | Description                                                    |
|-----------------------------------|-----------------------------------|----------------------------------------------------------------|
| `<hide-message>`                  | [{bdg-info}`index`](menu-index)   | Mark the current message for hiding (executed on mailbox sync) |
| `<history-search>`                | [{bdg-info}`editor`](menu-editor) | View the history list                                          |
| `<history-select-next-entry>`     | [{bdg-info}`editor`](menu-editor) | Select next newer entry in history list                        |
| `<history-select-previous-entry>` | [{bdg-info}`editor`](menu-editor) | Select next older entry in history list                        |

(fn-imap-fetch-mail)=
(fn-imap-logout-all)=
## I

| Function            | Used By                         | Description                              |
|---------------------|---------------------------------|------------------------------------------|
| `<imap-fetch-mail>` | [{bdg-info}`index`](menu-index) | Force retrieval of mail from IMAP server |
| `<imap-logout-all>` | [{bdg-info}`index`](menu-index) | Logout from all IMAP servers             |

(fn-limit-entries)=
(fn-limit-thread)=
(fn-link-threads)=
(fn-list-archive)=
(fn-list-help)=
(fn-list-owner)=
(fn-list-post)=
(fn-list-subscribe)=
(fn-list-unsubscribe)=
(fn-lowercase-word)=
## L

| Function             | Used By                             | Description                                              |
|----------------------|-------------------------------------|----------------------------------------------------------|
| `<limit-entries>`    | [{bdg-info}`generic`](menu-generic) | Show only entries matching a pattern                     |
| `<limit-thread>`     | [{bdg-info}`index`](menu-index)     | Show only messages belonging to the current thread       |
| `<link-threads>`     | [{bdg-info}`index`](menu-index)     | Make the tagged messages children of the current message |
| `<list-archive>`     | [{bdg-info}`list`](menu-list)       | Open the mailing list archive                            |
| `<list-help>`        | [{bdg-info}`list`](menu-list)       | Get mailing list help                                    |
| `<list-owner>`       | [{bdg-info}`list`](menu-list)       | Contact the mailing list owner                           |
| `<list-post>`        | [{bdg-info}`list`](menu-list)       | Post to the mailing list                                 |
| `<list-subscribe>`   | [{bdg-info}`list`](menu-list)       | Subscribe to the mailing list                            |
| `<list-unsubscribe>` | [{bdg-info}`list`](menu-list)       | Unsubscribe from the mailing list                        |
| `<lowercase-word>`   | [{bdg-info}`editor`](menu-editor)   | Convert the word in front of the cursor to lower case    |

(fn-mark-subthread-read)=
(fn-mark-thread-read)=
(fn-move-attachment-down)=
(fn-move-attachment-up)=
(fn-move-char-left)=
(fn-move-char-right)=
(fn-move-line-end)=
(fn-move-line-start)=
(fn-move-message-decoded)=
(fn-move-message-decrypted)=
(fn-move-message)=
(fn-move-word-left)=
(fn-move-word-right)=
## M

| Function                   | Used By                           | Description                                             |
|----------------------------|-----------------------------------|---------------------------------------------------------|
| `<mark-subthread-read>`    | [{bdg-info}`index`](menu-index)   | Mark the current subthread as read                      |
| `<mark-thread-read>`       | [{bdg-info}`index`](menu-index)   | Mark the current thread as read                         |
| `<move-attachment-down>`   | [{bdg-info}`attach`](menu-attach) | Move the current attachment down in the attachment list |
| `<move-attachment-up>`     | [{bdg-info}`attach`](menu-attach) | Move the current attachment up in the attachment list   |
| `<move-char-left>`         | [{bdg-info}`editor`](menu-editor) | Move the cursor one character to the left               |
| `<move-char-right>`        | [{bdg-info}`editor`](menu-editor) | Move the cursor one character to the right              |
| `<move-line-end>`          | [{bdg-info}`editor`](menu-editor) | Move the cursor to the end of the line                  |
| `<move-line-start>`        | [{bdg-info}`editor`](menu-editor) | Move the cursor to the beginning of the line            |
| `<move-message-decoded>`   | [{bdg-info}`index`](menu-index)   | Move the decoded (text/plain) message to a mailbox/file |
| `<move-message-decrypted>` | [{bdg-info}`index`](menu-index)   | Move the decrypted message to a mailbox/file            |
| `<move-message>`           | [{bdg-info}`index`](menu-index)   | Move the message to a mailbox/file                      |
| `<move-word-left>`         | [{bdg-info}`editor`](menu-editor) | Move the cursor to the beginning of the word            |
| `<move-word-right>`        | [{bdg-info}`editor`](menu-editor) | Move the cursor to the end of the word                  |

(fn-nntp-followup-message)=
(fn-nntp-forward-to-group)=
(fn-nntp-get-children)=
(fn-nntp-get-message)=
(fn-nntp-get-parent)=
(fn-nntp-mark-newsgroup-read)=
(fn-nntp-mark-newsgroup-unread)=
(fn-nntp-post-message)=
(fn-nntp-reconstruct-thread)=
## N

| Function                       | Used By                             | Description                                   |
|--------------------------------|-------------------------------------|-----------------------------------------------|
| `<nntp-followup-message>`      | [{bdg-info}`index`](menu-index)     | Followup to newsgroup                         |
| `<nntp-forward-to-group>`      | [{bdg-info}`index`](menu-index)     | Forward to newsgroup                          |
| `<nntp-get-children>`          | [{bdg-info}`index`](menu-index)     | Get all children of the current message       |
| `<nntp-get-message>`           | [{bdg-info}`index`](menu-index)     | Get message with 'Message-ID:'                |
| `<nntp-get-parent>`            | [{bdg-info}`index`](menu-index)     | Get parent of the current message             |
| `<nntp-mark-newsgroup-read>`   | [{bdg-info}`browser`](menu-browser) | Mark all articles in newsgroup as read        |
| `<nntp-mark-newsgroup-unread>` | [{bdg-info}`browser`](menu-browser) | Mark all articles in newsgroup as unread      |
| `<nntp-post-message>`          | [{bdg-info}`index`](menu-index)     | Post message to newsgroup                     |
| `<nntp-reconstruct-thread>`    | [{bdg-info}`index`](menu-index)     | Reconstruct thread containing current message |

(fn-pipe-entry)=
(fn-pop-fetch-mail)=
(fn-postpone-message)=
(fn-preview-scroll-end)=
(fn-preview-scroll-half-down)=
(fn-preview-scroll-half-up)=
(fn-preview-scroll-home)=
(fn-preview-scroll-line-down)=
(fn-preview-scroll-line-up)=
(fn-preview-scroll-page-down)=
(fn-preview-scroll-page-up)=
(fn-print-entry)=
(fn-purge-message)=
(fn-purge-pattern)=
(fn-purge-subthread)=
(fn-purge-thread)=
## P

| Function                     | Used By                             | Description                                                                                                     |
|------------------------------|-------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| `<pipe-entry>`               | [{bdg-info}`generic`](menu-generic) | Pipe the selected entry to a shell command                                                                      |
| `<pop-fetch-mail>`           | [{bdg-info}`index`](menu-index)     | Retrieve mail from POP server                                                                                   |
| `<postpone-message>`         | [{bdg-info}`compose`](menu-compose) | Save this message as draft and leave the Compose Dialog                                                         |
| `<preview-scroll-end>`       | [{bdg-info}`compose`](menu-compose) | Scroll to the bottom in the preview                                                                             |
| `<preview-scroll-half-down>` | [{bdg-info}`compose`](menu-compose) | Scroll down half a page in the preview                                                                          |
| `<preview-scroll-half-up>`   | [{bdg-info}`compose`](menu-compose) | Scroll up half a page in the preview                                                                            |
| `<preview-scroll-home>`      | [{bdg-info}`compose`](menu-compose) | Scroll to the top in the preview                                                                                |
| `<preview-scroll-line-down>` | [{bdg-info}`compose`](menu-compose) | Scroll down one line in the preview                                                                             |
| `<preview-scroll-line-up>`   | [{bdg-info}`compose`](menu-compose) | Scroll up one line in the preview                                                                               |
| `<preview-scroll-page-down>` | [{bdg-info}`compose`](menu-compose) | Scroll down one page in the preview                                                                             |
| `<preview-scroll-page-up>`   | [{bdg-info}`compose`](menu-compose) | Scroll up one page in the preview                                                                               |
| `<print-entry>`              | [{bdg-info}`generic`](menu-generic) | Print the selected entry                                                                                        |
| `<purge-message>`            | [{bdg-info}`index`](menu-index)     | Mark the current message for deletion bypassing the trash mailbox (executed on exit or sync)                    |
| `<purge-pattern>`            | [{bdg-info}`index`](menu-index)     | Mark non-hidden messages matching a pattern for deletion bypassing the trash mailbox (executed on exit or sync) |
| `<purge-subthread>`          | [{bdg-info}`index`](menu-index)     | Mark all messages in the current subthread for deletion bypassing the trash mailbox (executed on exit or sync)  |
| `<purge-thread>`             | [{bdg-info}`index`](menu-index)     | Mark all messages in the current thread for deletion bypassing the trash mailbox (executed on exit or sync)     |

(fn-quit)=
(fn-quote-next-char)=
## Q

| Function            | Used By                             | Description              |
|---------------------|-------------------------------------|--------------------------|
| `<quit>`            | [{bdg-info}`generic`](menu-generic) | Save changes and quit    |
| `<quote-next-char>` | [{bdg-info}`editor`](menu-editor)   | Quote the next typed key |

(fn-recall-draft-message)=
(fn-redraw-screen)=
(fn-reload-active)=
(fn-rename-file-on-disk)=
(fn-rename-mailbox)=
(fn-reply-to-all)=
(fn-reply-to-group-chat)=
(fn-reply-to-list)=
(fn-reply-to-sender)=
(fn-resend-message)=
(fn-run-command)=
(fn-run-shell-command)=
## R

| Function                 | Used By                             | Description                                         |
|--------------------------|-------------------------------------|-----------------------------------------------------|
| `<recall-draft-message>` | [{bdg-info}`index`](menu-index)     | Recall a postponed message                          |
| `<redraw-screen>`        | [{bdg-info}`generic`](menu-generic) | Clear and redraw the screen                         |
| `<reload-active>`        | [{bdg-info}`browser`](menu-browser) | Load list of all newsgroups from NNTP server        |
| `<rename-file-on-disk>`  | [{bdg-info}`compose`](menu-compose) | Rename/move an attached file                        |
| `<rename-mailbox>`       | [{bdg-info}`browser`](menu-browser) | Rename the current mailbox (IMAP only)              |
| `<reply-to-all>`         | [{bdg-info}`index`](menu-index)     | Reply to all recipients                             |
| `<reply-to-group-chat>`  | [{bdg-info}`index`](menu-index)     | Reply to all recipients preserving 'To:' and 'Cc:'  |
| `<reply-to-list>`        | [{bdg-info}`index`](menu-index)     | Reply to the mailing list                           |
| `<reply-to-sender>`      | [{bdg-info}`index`](menu-index)     | Reply to a message                                  |
| `<resend-message>`       | [{bdg-info}`index`](menu-index)     | Use the current message as a template for a new one |
| `<run-command>`          | [{bdg-info}`generic`](menu-generic) | Execute a NeoMutt command                           |
| `<run-shell-command>`    | [{bdg-info}`generic`](menu-generic) | Execute an external command in a subshell           |

(fn-save-attachment)=
(fn-save-message-copy)=
(fn-scroll-end)=
(fn-scroll-half-down)=
(fn-scroll-half-up)=
(fn-scroll-home)=
(fn-scroll-line-down)=
(fn-scroll-line-up)=
(fn-scroll-page-down)=
(fn-scroll-page-up)=
(fn-scroll-selection-to-bottom)=
(fn-scroll-selection-to-middle)=
(fn-scroll-selection-to-top)=
(fn-search-backward)=
(fn-search-forward)=
(fn-search-next)=
(fn-search-previous)=
(fn-select-entry-by-number)=
(fn-select-first-entry)=
(fn-select-last-entry)=
(fn-select-next-entry)=
(fn-select-next-new-entry)=
(fn-select-next-new-or-unread-entry)=
(fn-select-next-subtree)=
(fn-select-next-tree)=
(fn-select-next-undeleted-entry)=
(fn-select-next-unread-entry)=
(fn-select-next-unread-mailbox)=
(fn-select-page-bottom)=
(fn-select-page-middle)=
(fn-select-page-top)=
(fn-select-previous-entry)=
(fn-select-previous-new-entry)=
(fn-select-previous-new-or-unread-entry)=
(fn-select-previous-subtree)=
(fn-select-previous-tree)=
(fn-select-previous-undeleted-entry)=
(fn-select-previous-unread-entry)=
(fn-select-previous-unread-mailbox)=
(fn-select-tree-parent-entry)=
(fn-select-tree-root-entry)=
(fn-send-message)=
(fn-send-pgp-key)=
(fn-set-flag)=
(fn-show-full-path)=
(fn-show-identity)=
(fn-show-limit)=
(fn-show-mailboxes)=
(fn-show-sender-address)=
(fn-show-version)=
(fn-sidebar-activate-entry)=
(fn-sidebar-scroll-end)=
(fn-sidebar-scroll-half-down)=
(fn-sidebar-scroll-half-up)=
(fn-sidebar-scroll-home)=
(fn-sidebar-scroll-line-down)=
(fn-sidebar-scroll-line-up)=
(fn-sidebar-scroll-page-down)=
(fn-sidebar-scroll-page-up)=
(fn-sidebar-scroll-selection-to-bottom)=
(fn-sidebar-scroll-selection-to-middle)=
(fn-sidebar-scroll-selection-to-top)=
(fn-sidebar-search)=
(fn-sidebar-select-entry-by-number)=
(fn-sidebar-select-first-entry)=
(fn-sidebar-select-last-entry)=
(fn-sidebar-select-next-entry)=
(fn-sidebar-select-next-new-entry)=
(fn-sidebar-select-page-bottom)=
(fn-sidebar-select-page-middle)=
(fn-sidebar-select-page-top)=
(fn-sidebar-select-previous-entry)=
(fn-sidebar-select-previous-new-entry)=
(fn-sidebar-toggle-virtual)=
(fn-sidebar-toggle-visible)=
(fn-skip-headers)=
(fn-skip-quoted-text)=
(fn-sort-entries-reverse)=
(fn-sort-entries)=
(fn-subscribe-pattern)=
(fn-subscribe)=
(fn-sync-mailbox)=
## S

| Function                                | Used By                                                     | Description                                                   |
|-----------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------|
| `<save-attachment>`                     | [{bdg-info}`attach`](menu-attach)                           | Save message/attachment to a mailbox/file                     |
| `<save-message-copy>`                   | [{bdg-info}`compose`](menu-compose)                         | Save a copy of this message to a mailbox                      |
| `<scroll-end>`                          | [{bdg-info}`generic`](menu-generic)                         | Scroll to the bottom                                          |
| `<scroll-half-down>`                    | [{bdg-info}`generic`](menu-generic)                         | Scroll down half a page                                       |
| `<scroll-half-up>`                      | [{bdg-info}`generic`](menu-generic)                         | Scroll up half a page                                         |
| `<scroll-home>`                         | [{bdg-info}`generic`](menu-generic)                         | Scroll to the top                                             |
| `<scroll-line-down>`                    | [{bdg-info}`generic`](menu-generic)                         | Scroll down one line                                          |
| `<scroll-line-up>`                      | [{bdg-info}`generic`](menu-generic)                         | Scroll up one line                                            |
| `<scroll-page-down>`                    | [{bdg-info}`generic`](menu-generic)                         | Scroll down one page                                          |
| `<scroll-page-up>`                      | [{bdg-info}`generic`](menu-generic)                         | Scroll up one page                                            |
| `<scroll-selection-to-bottom>`          | [{bdg-info}`generic`](menu-generic)                         | Scroll the selection to the bottom of the page                |
| `<scroll-selection-to-middle>`          | [{bdg-info}`generic`](menu-generic)                         | Scroll the selection to the middle of the page                |
| `<scroll-selection-to-top>`             | [{bdg-info}`generic`](menu-generic)                         | Scroll the selection to the top of the page                   |
| `<search-backward>`                     | [{bdg-info}`generic`](menu-generic)                         | Search backward for a regular expression                      |
| `<search-forward>`                      | [{bdg-info}`generic`](menu-generic)                         | Search forward for a regular expression                       |
| `<search-next>`                         | [{bdg-info}`generic`](menu-generic)                         | Search for next match                                         |
| `<search-previous>`                     | [{bdg-info}`generic`](menu-generic)                         | Search for next match in opposite direction                   |
| `<select-entry-by-number>`              | [{bdg-info}`generic`](menu-generic)                         | Select an entry by its index number                           |
| `<select-first-entry>`                  | [{bdg-info}`generic`](menu-generic)                         | Select the first entry                                        |
| `<select-last-entry>`                   | [{bdg-info}`generic`](menu-generic)                         | Select the last entry                                         |
| `<select-next-entry>`                   | [{bdg-info}`generic`](menu-generic)                         | Select the next entry                                         |
| `<select-next-new-entry>`               | [{bdg-info}`index`](menu-index)                             | Select the next new message                                   |
| `<select-next-new-or-unread-entry>`     | [{bdg-info}`index`](menu-index)                             | Select the next new or unread message                         |
| `<select-next-subtree>`                 | [{bdg-info}`generic`](menu-generic)                         | Select the next subtree                                       |
| `<select-next-tree>`                    | [{bdg-info}`generic`](menu-generic)                         | Select the next tree                                          |
| `<select-next-undeleted-entry>`         | [{bdg-info}`index`](menu-index)                             | Select the next undeleted message                             |
| `<select-next-unread-entry>`            | [{bdg-info}`index`](menu-index)                             | Select the next unread message                                |
| `<select-next-unread-mailbox>`          | [{bdg-info}`index`](menu-index)                             | Open next mailbox with new mail                               |
| `<select-page-bottom>`                  | [{bdg-info}`generic`](menu-generic)                         | Select the entry at the bottom of the page                    |
| `<select-page-middle>`                  | [{bdg-info}`generic`](menu-generic)                         | Select the entry in the middle of the page                    |
| `<select-page-top>`                     | [{bdg-info}`generic`](menu-generic)                         | Select the entry at the top of the page                       |
| `<select-previous-entry>`               | [{bdg-info}`generic`](menu-generic)                         | Select the previous entry                                     |
| `<select-previous-new-entry>`           | [{bdg-info}`index`](menu-index)                             | Select the previous new message                               |
| `<select-previous-new-or-unread-entry>` | [{bdg-info}`index`](menu-index)                             | Select the previous new or unread message                     |
| `<select-previous-subtree>`             | [{bdg-info}`generic`](menu-generic)                         | Select the previous subtree                                   |
| `<select-previous-tree>`                | [{bdg-info}`generic`](menu-generic)                         | Select the previous tree                                      |
| `<select-previous-undeleted-entry>`     | [{bdg-info}`index`](menu-index)                             | Select the previous undeleted message                         |
| `<select-previous-unread-entry>`        | [{bdg-info}`index`](menu-index)                             | Select the previous unread message                            |
| `<select-previous-unread-mailbox>`      | [{bdg-info}`index`](menu-index)                             | Open previous mailbox with new mail                           |
| `<select-tree-parent-entry>`            | [{bdg-info}`generic`](menu-generic)                         | Select the parent entry in the tree                           |
| `<select-tree-root-entry>`              | [{bdg-info}`generic`](menu-generic)                         | Select the root entry of the tree                             |
| `<send-message>`                        | [{bdg-info}`compose`](menu-compose)                         | Send this message                                             |
| `<send-pgp-key>`                        | [{bdg-info}`index`](menu-index)                             | Mail a PGP public key                                         |
| `<set-flag>`                            | [{bdg-info}`index`](menu-index)                             | Set a message flag, e.g. important, new, replied              |
| `<show-full-path>`                      | [{bdg-info}`browser`](menu-browser)                         | Show the absolute path of the current entry                   |
| `<show-identity>`                       | [{bdg-info}`pgp`](menu-pgp) [{bdg-info}`smime`](menu-smime) | Show the identity of the key/certificate                      |
| `<show-limit>`                          | [{bdg-info}`generic`](menu-generic)                         | Show the currently active limit pattern                       |
| `<show-mailboxes>`                      | [{bdg-info}`index`](menu-index)                             | Show list of mailboxes with new mail                          |
| `<show-sender-address>`                 | [{bdg-info}`index`](menu-index)                             | Show the address of the sender                                |
| `<show-version>`                        | [{bdg-info}`generic`](menu-generic)                         | Show the NeoMutt version number and date                      |
| `<sidebar-activate-entry>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Open the highlighted mailbox                                  |
| `<sidebar-scroll-end>`                  | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll to the bottom                                          |
| `<sidebar-scroll-half-down>`            | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll down half a page                                       |
| `<sidebar-scroll-half-up>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll up half a page                                         |
| `<sidebar-scroll-home>`                 | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll to the top                                             |
| `<sidebar-scroll-line-down>`            | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll down one line                                          |
| `<sidebar-scroll-line-up>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll up one line                                            |
| `<sidebar-scroll-page-down>`            | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll down one page                                          |
| `<sidebar-scroll-page-up>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll up one page                                            |
| `<sidebar-scroll-selection-to-bottom>`  | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll the highlight to the bottom of the page                |
| `<sidebar-scroll-selection-to-middle>`  | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll the highlight to the middle of the page                |
| `<sidebar-scroll-selection-to-top>`     | [{bdg-info}`sidebar`](menu-sidebar)                         | Scroll the highlight to the top of the page                   |
| `<sidebar-search>`                      | [{bdg-info}`sidebar`](menu-sidebar)                         | Fuzzy search the sidebar                                      |
| `<sidebar-select-entry-by-number>`      | [{bdg-info}`sidebar`](menu-sidebar)                         | Select a mailbox by its index number                          |
| `<sidebar-select-first-entry>`          | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the first mailbox                                   |
| `<sidebar-select-last-entry>`           | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the last mailbox                                    |
| `<sidebar-select-next-entry>`           | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the next mailbox                                    |
| `<sidebar-select-next-new-entry>`       | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the next mailbox with new mail                      |
| `<sidebar-select-page-bottom>`          | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the mailbox at the bottom of the page               |
| `<sidebar-select-page-middle>`          | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the mailbox in the middle of the page               |
| `<sidebar-select-page-top>`             | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the mailbox at the top of the page                  |
| `<sidebar-select-previous-entry>`       | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the previous mailbox                                |
| `<sidebar-select-previous-new-entry>`   | [{bdg-info}`sidebar`](menu-sidebar)                         | Highlight the previous mailbox with new mail                  |
| `<sidebar-toggle-virtual>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Toggle between mailboxes and virtual mailboxes                |
| `<sidebar-toggle-visible>`              | [{bdg-info}`sidebar`](menu-sidebar)                         | Show/hide the sidebar                                         |
| `<skip-headers>`                        | [{bdg-info}`pager`](menu-pager)                             | Scroll to first line after the headers                        |
| `<skip-quoted-text>`                    | [{bdg-info}`pager`](menu-pager)                             | Scroll past the next quoted block                             |
| `<sort-entries-reverse>`                | [{bdg-info}`generic`](menu-generic)                         | Sort entries in reverse order                                 |
| `<sort-entries>`                        | [{bdg-info}`generic`](menu-generic)                         | Sort entries                                                  |
| `<subscribe-pattern>`                   | [{bdg-info}`browser`](menu-browser)                         | Subscribe to newsgroups matching a pattern                    |
| `<subscribe>`                           | [{bdg-info}`browser`](menu-browser)                         | Subscribe to current mbox (IMAP/NNTP only)                    |
| `<sync-mailbox>`                        | [{bdg-info}`index`](menu-index)                             | Commit pending changes to the mailbox, e.g. perform deletions |

(fn-tag-pattern)=
(fn-test-for-inline-pgp)=
(fn-toggle-all-trees)=
(fn-toggle-disposition)=
(fn-toggle-enabled)=
(fn-toggle-important-flag)=
(fn-toggle-mailbox-readonly)=
(fn-toggle-mailboxes)=
(fn-toggle-new-flag)=
(fn-toggle-prefer-encrypt)=
(fn-toggle-quoted-text)=
(fn-toggle-read-messages)=
(fn-toggle-recode)=
(fn-toggle-search-highlighting)=
(fn-toggle-subscribed)=
(fn-toggle-tag)=
(fn-toggle-tag-subtree)=
(fn-toggle-tag-tree)=
(fn-toggle-tree)=
(fn-toggle-unlink)=
(fn-transpose-chars)=
## T

| Function                       | Used By                                 | Description                                                                                   |
|--------------------------------|-----------------------------------------|-----------------------------------------------------------------------------------------------|
| `<tag-pattern>`                | [{bdg-info}`generic`](menu-generic)     | Tag entries matching a pattern                                                                |
| `<test-for-inline-pgp>`        | [{bdg-info}`index`](menu-index)         | Check whether the email contains an inline PGP signature                                      |
| `<toggle-all-trees>`           | [{bdg-info}`generic`](menu-generic)     | Collapse/expand all trees                                                                     |
| `<toggle-disposition>`         | [{bdg-info}`attach`](menu-attach)       | Toggle the 'Content-Disposition:' of the current attachment between 'inline' and 'attachment' |
| `<toggle-enabled>`             | [{bdg-info}`autocrypt`](menu-autocrypt) | Enable/disable the selected account                                                           |
| `<toggle-important-flag>`      | [{bdg-info}`index`](menu-index)         | Toggle the 'important' flag of the current message                                            |
| `<toggle-mailbox-readonly>`    | [{bdg-info}`index`](menu-index)         | Toggle whether the mailbox will be rewritten                                                  |
| `<toggle-mailboxes>`           | [{bdg-info}`browser`](menu-browser)     | Toggle whether to browse mailboxes or all files                                               |
| `<toggle-new-flag>`            | [{bdg-info}`index`](menu-index)         | Toggle the 'new' flag of the current message                                                  |
| `<toggle-prefer-encrypt>`      | [{bdg-info}`autocrypt`](menu-autocrypt) | Toggle the prefer-encrypt attribute of the selected account                                   |
| `<toggle-quoted-text>`         | [{bdg-info}`pager`](menu-pager)         | Show/hide quoted text                                                                         |
| `<toggle-read-messages>`       | [{bdg-info}`index`](menu-index)         | Show/hide read messages (adjusts the limit pattern)                                           |
| `<toggle-recode>`              | [{bdg-info}`attach`](menu-attach)       | Toggle recoding of this attachment                                                            |
| `<toggle-search-highlighting>` | [{bdg-info}`pager`](menu-pager)         | Show/hide highlighting of search matches                                                      |
| `<toggle-subscribed>`          | [{bdg-info}`browser`](menu-browser)     | Toggle view all/subscribed mailboxes (IMAP only)                                              |
| `<toggle-tag-subtree>`         | [{bdg-info}`generic`](menu-generic)     | Tag/untag the current subtree                                                                 |
| `<toggle-tag-tree>`            | [{bdg-info}`generic`](menu-generic)     | Tag/untag the current tree                                                                    |
| `<toggle-tag>`                 | [{bdg-info}`generic`](menu-generic)     | Tag/untag the selected entry                                                                  |
| `<toggle-tree>`                | [{bdg-info}`generic`](menu-generic)     | Collapse/expand the current tree                                                              |
| `<toggle-unlink>`              | [{bdg-info}`attach`](menu-attach)       | Toggle whether to delete file after sending it                                                |
| `<transpose-chars>`            | [{bdg-info}`editor`](menu-editor)       | Transpose character under cursor with the previous one                                        |

(fn-undelete-alias)=
(fn-undelete-attachment)=
(fn-undelete-message)=
(fn-undelete-pattern)=
(fn-undelete-subthread)=
(fn-undelete-thread)=
(fn-unfold-all-trees)=
(fn-unfold-tree)=
(fn-ungroup-attachments)=
(fn-unset-flag)=
(fn-unsubscribe-pattern)=
(fn-unsubscribe)=
(fn-untag-pattern)=
(fn-update-encoding)=
(fn-uppercase-word)=
## U

| Function                | Used By                             | Description                                                |
|-------------------------|-------------------------------------|------------------------------------------------------------|
| `<undelete-alias>`      | [{bdg-info}`alias`](menu-alias)     | Unmark the selected alias for deletion                     |
| `<undelete-attachment>` | [{bdg-info}`attach`](menu-attach)   | Unmark the current attachment for deletion                 |
| `<undelete-message>`    | [{bdg-info}`index`](menu-index)     | Unmark the current message for deletion                    |
| `<undelete-pattern>`    | [{bdg-info}`index`](menu-index)     | Unmark non-hidden messages matching a pattern for deletion |
| `<undelete-subthread>`  | [{bdg-info}`index`](menu-index)     | Unmark all messages in the current subthread for deletion  |
| `<undelete-thread>`     | [{bdg-info}`index`](menu-index)     | Unmark all messages in the current thread for deletion     |
| `<unfold-all-trees>`    | [{bdg-info}`generic`](menu-generic) | Expand all trees                                           |
| `<unfold-tree>`         | [{bdg-info}`generic`](menu-generic) | Expand the current tree                                    |
| `<ungroup-attachments>` | [{bdg-info}`attach`](menu-attach)   | Ungroup the children of the current 'multipart' attachment |
| `<unset-flag>`          | [{bdg-info}`index`](menu-index)     | Unset a message flag, e.g. important, new, replied         |
| `<unsubscribe-pattern>` | [{bdg-info}`browser`](menu-browser) | Unsubscribe from newsgroups matching a pattern             |
| `<unsubscribe>`         | [{bdg-info}`browser`](menu-browser) | Unsubscribe from current mbox (IMAP/NNTP only)             |
| `<untag-pattern>`       | [{bdg-info}`generic`](menu-generic) | Untag entries matching a pattern                           |
| `<update-encoding>`     | [{bdg-info}`attach`](menu-attach)   | Update an attachment's encoding info                       |
| `<uppercase-word>`      | [{bdg-info}`editor`](menu-editor)   | Convert the word in front of the cursor to upper case      |

(fn-vfolder-create-from-query-readonly)=
(fn-vfolder-create-from-query)=
(fn-vfolder-reset-window)=
(fn-vfolder-shift-window-back)=
(fn-vfolder-shift-window-forward)=
(fn-view-address-query)=
(fn-view-aliases)=
(fn-view-attachments)=
(fn-view-autocrypt-accounts)=
(fn-view-autocrypt-options)=
(fn-view-keycodes)=
(fn-view-list-actions)=
(fn-view-pgp-options)=
(fn-view-smime-options)=
## V

| Function                               | Used By                             | Description                                                  |
|----------------------------------------|-------------------------------------|--------------------------------------------------------------|
| `<vfolder-create-from-query-readonly>` | [{bdg-info}`index`](menu-index)     | Generate a read-only virtual folder from a query             |
| `<vfolder-create-from-query>`          | [{bdg-info}`index`](menu-index)     | Generate a virtual folder from a query                       |
| `<vfolder-reset-window>`               | [{bdg-info}`index`](menu-index)     | Reset the time window of the virtual folder to the present   |
| `<vfolder-shift-window-back>`          | [{bdg-info}`index`](menu-index)     | Shift the time window of the virtual folder backwards        |
| `<vfolder-shift-window-forward>`       | [{bdg-info}`index`](menu-index)     | Shift the time window of the virtual folder forwards         |
| `<view-address-query>`                 | [{bdg-info}`index`](menu-index)     | Look up contacts in an external address book                 |
| `<view-address-query>`                 | [{bdg-info}`query`](menu-query)     | Replace the contacts with a new external address book lookup |
| `<view-aliases>`                       | [{bdg-info}`index`](menu-index)     | Look up aliases in the (built-in) address book               |
| `<view-attachments>`                   | [{bdg-info}`index`](menu-index)     | List the attachments of the current message                  |
| `<view-autocrypt-accounts>`            | [{bdg-info}`index`](menu-index)     | Manage Autocrypt accounts                                    |
| `<view-autocrypt-options>`             | [{bdg-info}`compose`](menu-compose) | Show Autocrypt options                                       |
| `<view-keycodes>`                      | [{bdg-info}`generic`](menu-generic) | Show the keycodes for key presses                            |
| `<view-list-actions>`                  | [{bdg-info}`index`](menu-index)     | Perform a mailing list action                                |
| `<view-pgp-options>`                   | [{bdg-info}`compose`](menu-compose) | Show PGP options                                             |
| `<view-smime-options>`                 | [{bdg-info}`compose`](menu-compose) | Show S/MIME options                                          |

---

## Deprecated

A recent release of NeoMutt renamed and regrouped many functions for consistency.
If your NeoMutt supports them, it's recommended to use the new names.

All the old function names are still supported for backwards compatibility.

| Function                            | Used By                                                     | Renamed to                                                                                                        |
|-------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `<alias-dialog>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<view-aliases>`](fn-view-aliases)                                               |
| `<attach-key>`                      | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<attach-pgp-key>`](fn-attach-pgp-key)                                           |
| `<autocrypt-acct-menu>`             | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<view-autocrypt-accounts>`](fn-view-autocrypt-accounts)                         |
| `<autocrypt-menu>`                  | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<view-autocrypt-options>`](fn-view-autocrypt-options)                           |
| `<bottom>`                          | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-last-entry>`](fn-select-last-entry)                                     |
| `<bottom-page>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-page-bottom>`](fn-select-page-bottom)                                   |
| `<buffy-cycle>`                     | [{bdg-info}`editor`](menu-editor)                           | {bdg-warning-line}`Renamed to:` [`<complete-mailbox>`](fn-complete-mailbox)                                       |
| `<buffy-list>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<show-mailboxes>`](fn-show-mailboxes)                                           |
| `<catchup>`                         | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<nntp-mark-newsgroup-read>`](fn-nntp-mark-newsgroup-read)                       |
| `<change-dir>`                      | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<goto-directory>`](fn-goto-directory)                                           |
| `<change-vfolder>`                  | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<change-vfolder>`](fn-change-vfolder)                                           |
| `<check-new>`                       | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<check-stats>`](fn-check-stats)                                                 |
| `<clear-flag>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<unset-flag>`](fn-unset-flag)                                                   |
| `<close-all-threads>`               | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<fold-all-trees>`](fn-fold-all-trees)                                           |
| `<close-thread>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<fold-tree>`](fn-fold-tree)                                                     |
| `<collapse-all>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-all-trees>`](fn-toggle-all-trees)                                       |
| `<collapse-parts>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tree>`](fn-toggle-tree)                                                 |
| `<collapse-thread>`                 | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tree>`](fn-toggle-tree)                                                 |
| `<copy-file>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<save-attachment>`](fn-save-attachment)                                         |
| `<create-autocrypt-account>`        | [{bdg-info}`autocrypt`](menu-autocrypt)                     | {bdg-warning-line}`Renamed to:` [`<create-account>`](fn-create-account)                                           |
| `<current-bottom>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-selection-to-bottom>`](fn-scroll-selection-to-bottom)                   |
| `<current-middle>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-selection-to-middle>`](fn-scroll-selection-to-middle)                   |
| `<current-top>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-selection-to-top>`](fn-scroll-selection-to-top)                         |
| `<decode-copy>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<copy-message-decoded>`](fn-copy-message-decoded)                               |
| `<decode-save>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<move-message-decoded>`](fn-move-message-decoded)                               |
| `<decrypt-copy>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<copy-message-decrypted>`](fn-copy-message-decrypted)                           |
| `<decrypt-save>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<move-message-decrypted>`](fn-move-message-decrypted)                           |
| `<delete-autocrypt-account>`        | [{bdg-info}`autocrypt`](menu-autocrypt)                     | {bdg-warning-line}`Renamed to:` [`<delete-account>`](fn-delete-account)                                           |
| `<delete-entry>`                    | [{bdg-info}`alias`](menu-alias)                             | {bdg-warning-line}`Renamed to:` [`<delete-alias>`](fn-delete-alias)                                               |
| `<delete-entry>`                    | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<delete-attachment>`](fn-delete-attachment)                                     |
| `<delete-entry>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<delete-message>`](fn-delete-message)                                           |
| `<descend-directory>`               | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<goto-selected-directory>`](fn-goto-selected-directory)                         |
| `<display-address>`                 | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<show-sender-address>`](fn-show-sender-address)                                 |
| `<display-filename>`                | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<show-full-path>`](fn-show-full-path)                                           |
| `<display-toggle-weed>`             | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<display-message-headers>`](fn-display-message-headers)                         |
| `<edit>`                            | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-raw-message>`](fn-edit-raw-message)                                       |
| `<edit-description>`                | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-content-description>`](fn-edit-content-description)                       |
| `<edit-encoding>`                   | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-content-transfer-encoding>`](fn-edit-content-transfer-encoding)           |
| `<edit-fcc>`                        | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<edit-sent-mailbox>`](fn-edit-sent-mailbox)                                     |
| `<edit-label>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-x-label>`](fn-edit-x-label)                                               |
| `<edit-language>`                   | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-content-language>`](fn-edit-content-language)                             |
| `<edit-mime>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-mime>`](fn-edit-mime)                                                     |
| `<edit-or-view-raw-message>`        | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-raw-message>`](fn-edit-raw-message)                                       |
| `<edit-type>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-content-id>`](fn-edit-content-id)                                         |
| `<edit-type>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-content-type>`](fn-edit-content-type)                                     |
| `<end-cond>`                        | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<apply-to-tagged-end>`](fn-apply-to-tagged-end)                                 |
| `<enter-command>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<run-command>`](fn-run-command)                                                 |
| `<enter-mask>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<limit-entries>`](fn-limit-entries)                                             |
| `<entire-thread>`                   | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<fetch-entire-thread>`](fn-fetch-entire-thread)                                 |
| `<error-history>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<display-log>`](fn-display-log)                                                 |
| `<fetch-mail>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<pop-fetch-mail>`](fn-pop-fetch-mail)                                           |
| `<filter-entry>`                    | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<filter-attachment>`](fn-filter-attachment)                                     |
| `<first-entry>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-first-entry>`](fn-select-first-entry)                                   |
| `<flag-message>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<toggle-important-flag>`](fn-toggle-important-flag)                             |
| `<followup-message>`                | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-followup-message>`](fn-nntp-followup-message)                             |
| `<forward-to-group>`                | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-forward-to-group>`](fn-nntp-forward-to-group)                             |
| `<get-children>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-get-children>`](fn-nntp-get-children)                                     |
| `<get-message>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-get-message>`](fn-nntp-get-message)                                       |
| `<get-parent>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-get-parent>`](fn-nntp-get-parent)                                         |
| `<group-chat-reply>`                | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-group-chat>`](fn-reply-to-group-chat)                                 |
| `<group-reply>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-all>`](fn-reply-to-all)                                               |
| `<half-down>`                       | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-half-down>`](fn-scroll-half-down)                                       |
| `<half-up>`                         | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-half-up>`](fn-scroll-half-up)                                           |
| `<help>`                            | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<display-help>`](fn-display-help)                                               |
| `<history-down>`                    | [{bdg-info}`editor`](menu-editor)                           | {bdg-warning-line}`Renamed to:` [`<history-select-next-entry>`](fn-history-select-next-entry)                     |
| `<history-up>`                      | [{bdg-info}`editor`](menu-editor)                           | {bdg-warning-line}`Renamed to:` [`<history-select-previous-entry>`](fn-history-select-previous-entry)             |
| `<ispell>`                          | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<check-spelling>`](fn-check-spelling)                                           |
| `<jump>`                            | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-entry-by-number>`](fn-select-entry-by-number)                           |
| `<last-entry>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-last-entry>`](fn-select-last-entry)                                     |
| `<limit>`                           | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<limit-entries>`](fn-limit-entries)                                             |
| `<limit-current-thread>`            | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<limit-thread>`](fn-limit-thread)                                               |
| `<list-action>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<view-list-actions>`](fn-view-list-actions)                                     |
| `<mail>`                            | [{bdg-info}`alias`](menu-alias)                             | {bdg-warning-line}`Renamed to:` [`<compose-message>`](fn-compose-message)                                         |
| `<mail>`                            | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<compose-message>`](fn-compose-message)                                         |
| `<mail>`                            | [{bdg-info}`query`](menu-query)                             | {bdg-warning-line}`Renamed to:` [`<compose-message>`](fn-compose-message)                                         |
| `<mail-key>`                        | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<send-pgp-key>`](fn-send-pgp-key)                                               |
| `<mailbox-cycle>`                   | [{bdg-info}`editor`](menu-editor)                           | {bdg-warning-line}`Renamed to:` [`<complete-mailbox>`](fn-complete-mailbox)                                       |
| `<mailbox-list>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<show-mailboxes>`](fn-show-mailboxes)                                           |
| `<mark-as-new>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<toggle-new-flag>`](fn-toggle-new-flag)                                         |
| `<mark-message>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<create-message-hotkey>`](fn-create-message-hotkey)                             |
| `<middle-page>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-page-middle>`](fn-select-page-middle)                                   |
| `<modify-labels>`                   | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-tags>`](fn-edit-tags)                                                     |
| `<modify-labels-then-hide>`         | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-tags-then-hide>`](fn-edit-tags-then-hide)                                 |
| `<modify-tags>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-tags>`](fn-edit-tags)                                                     |
| `<modify-tags-then-hide>`           | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-tags-then-hide>`](fn-edit-tags-then-hide)                                 |
| `<move-down>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<move-attachment-down>`](fn-move-attachment-down)                               |
| `<move-up>`                         | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<move-attachment-up>`](fn-move-attachment-up)                                   |
| `<new-mime>`                        | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<attach-new-mime>`](fn-attach-new-mime)                                         |
| `<next-entry>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-next-entry>`](fn-select-next-entry)                                     |
| `<next-line>`                       | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-line-down>`](fn-scroll-line-down)                                       |
| `<next-new>`                        | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-next-new-entry>`](fn-select-next-new-entry)                             |
| `<next-new-then-unread>`            | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-next-new-or-unread-entry>`](fn-select-next-new-or-unread-entry)         |
| `<next-page>`                       | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-page-down>`](fn-scroll-page-down)                                       |
| `<next-subthread>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-next-subtree>`](fn-select-next-subtree)                                 |
| `<next-thread>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-next-tree>`](fn-select-next-tree)                                       |
| `<next-undeleted>`                  | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-next-undeleted-entry>`](fn-select-next-undeleted-entry)                 |
| `<next-unread>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-next-unread-entry>`](fn-select-next-unread-entry)                       |
| `<next-unread-mailbox>`             | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-next-unread-mailbox>`](fn-select-next-unread-mailbox)                   |
| `<open-all-threads>`                | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<unfold-all-trees>`](fn-unfold-all-trees)                                       |
| `<open-thread>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<unfold-tree>`](fn-unfold-tree)                                                 |
| `<parent-message>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-tree-parent-entry>`](fn-select-tree-parent-entry)                       |
| `<pgp-menu>`                        | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<view-pgp-options>`](fn-view-pgp-options)                                       |
| `<pipe-message>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<pipe-entry>`](fn-pipe-entry)                                                   |
| `<post-message>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-post-message>`](fn-nntp-post-message)                                     |
| `<preview-select-first-entry>`      | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<preview-scroll-home>`](fn-preview-scroll-home)                                 |
| `<preview-select-last-entry>`       | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<preview-scroll-end>`](fn-preview-scroll-end)                                   |
| `<previous-entry>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-previous-entry>`](fn-select-previous-entry)                             |
| `<previous-line>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-line-up>`](fn-scroll-line-up)                                           |
| `<previous-new>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-new-entry>`](fn-select-previous-new-entry)                     |
| `<previous-new-then-unread>`        | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-new-or-unread-entry>`](fn-select-previous-new-or-unread-entry) |
| `<previous-page>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<scroll-page-up>`](fn-scroll-page-up)                                           |
| `<previous-subthread>`              | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-previous-subtree>`](fn-select-previous-subtree)                         |
| `<previous-thread>`                 | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-previous-tree>`](fn-select-previous-tree)                               |
| `<previous-undeleted>`              | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-undeleted-entry>`](fn-select-previous-undeleted-entry)         |
| `<previous-unread>`                 | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-unread-entry>`](fn-select-previous-unread-entry)               |
| `<previous-unread-mailbox>`         | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-unread-mailbox>`](fn-select-previous-unread-mailbox)           |
| `<print-message>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<print-entry>`](fn-print-entry)                                                 |
| `<quasi-delete>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<hide-message>`](fn-hide-message)                                               |
| `<query>`                           | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<view-address-query>`](fn-view-address-query)                                   |
| `<query>`                           | [{bdg-info}`query`](menu-query)                             | {bdg-warning-line}`Renamed to:` [`<view-address-query>`](fn-view-address-query)                                   |
| `<query-append>`                    | [{bdg-info}`query`](menu-query)                             | {bdg-warning-line}`Renamed to:` [`<append-address-query>`](fn-append-address-query)                               |
| `<read-subthread>`                  | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<mark-subthread-read>`](fn-mark-subthread-read)                                 |
| `<read-thread>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<mark-thread-read>`](fn-mark-thread-read)                                       |
| `<recall-message>`                  | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<recall-draft-message>`](fn-recall-draft-message)                               |
| `<reconstruct-thread>`              | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<nntp-reconstruct-thread>`](fn-nntp-reconstruct-thread)                         |
| `<refresh>`                         | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<redraw-screen>`](fn-redraw-screen)                                             |
| `<rename-attachment>`               | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<edit-attachment-name>`](fn-edit-attachment-name)                               |
| `<rename-file>`                     | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<rename-file-on-disk>`](fn-rename-file-on-disk)                                 |
| `<reply>`                           | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-sender>`](fn-reply-to-sender)                                         |
| `<reply-all>`                       | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-all>`](fn-reply-to-all)                                               |
| `<reply-group-chat>`                | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-group-chat>`](fn-reply-to-group-chat)                                 |
| `<reply-sender>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<reply-to-sender>`](fn-reply-to-sender)                                         |
| `<root-message>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-tree-root-entry>`](fn-select-tree-root-entry)                           |
| `<save-entry>`                      | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<save-attachment>`](fn-save-attachment)                                         |
| `<save-message>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<move-message>`](fn-move-message)                                               |
| `<search>`                          | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<search-forward>`](fn-search-forward)                                           |
| `<search-opposite>`                 | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<search-previous>`](fn-search-previous)                                         |
| `<search-reverse>`                  | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<search-backward>`](fn-search-backward)                                         |
| `<search-toggle>`                   | [{bdg-info}`pager`](menu-pager)                             | {bdg-warning-line}`Renamed to:` [`<toggle-search-highlighting>`](fn-toggle-search-highlighting)                   |
| `<select-entry>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<activate-entry>`](fn-activate-entry)                                           |
| `<select-new>`                      | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<enter-new-filename>`](fn-enter-new-filename)                                   |
| `<select-previous-unread>`          | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<select-previous-unread-entry>`](fn-select-previous-unread-entry)               |
| `<shell-escape>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<run-shell-command>`](fn-run-shell-command)                                     |
| `<show-log-messages>`               | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<display-log>`](fn-display-log)                                                 |
| `<sidebar-first>`                   | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-first-entry>`](fn-sidebar-select-first-entry)                   |
| `<sidebar-last>`                    | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-last-entry>`](fn-sidebar-select-last-entry)                     |
| `<sidebar-next>`                    | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-next-entry>`](fn-sidebar-select-next-entry)                     |
| `<sidebar-next-new>`                | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-next-new-entry>`](fn-sidebar-select-next-new-entry)             |
| `<sidebar-open>`                    | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-activate-entry>`](fn-sidebar-activate-entry)                           |
| `<sidebar-page-down>`               | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-scroll-page-down>`](fn-sidebar-scroll-page-down)                       |
| `<sidebar-page-up>`                 | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-scroll-page-up>`](fn-sidebar-scroll-page-up)                           |
| `<sidebar-prev>`                    | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-previous-entry>`](fn-sidebar-select-previous-entry)             |
| `<sidebar-prev-new>`                | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-select-previous-new-entry>`](fn-sidebar-select-previous-new-entry)     |
| `<sidebar-start-search>`            | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-search>`](fn-sidebar-search)                                           |
| `<sidebar-toggle-virtual>`          | [{bdg-info}`sidebar`](menu-sidebar)                         | {bdg-warning-line}`Renamed to:` [`<sidebar-toggle-virtual>`](fn-sidebar-toggle-virtual)                           |
| `<skip-quoted>`                     | [{bdg-info}`pager`](menu-pager)                             | {bdg-warning-line}`Renamed to:` [`<skip-quoted-text>`](fn-skip-quoted-text)                                       |
| `<smime-menu>`                      | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<view-smime-options>`](fn-view-smime-options)                                   |
| `<sort>`                            | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<sort-entries>`](fn-sort-entries)                                               |
| `<sort-alias>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<sort-entries>`](fn-sort-entries)                                               |
| `<sort-alias-reverse>`              | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<sort-entries-reverse>`](fn-sort-entries-reverse)                               |
| `<sort-mailbox>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<sort-entries>`](fn-sort-entries)                                               |
| `<sort-reverse>`                    | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<sort-entries-reverse>`](fn-sort-entries-reverse)                               |
| `<tag-entry>`                       | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tag>`](fn-toggle-tag)                                                   |
| `<tag-message>`                     | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tag>`](fn-toggle-tag)                                                   |
| `<tag-prefix>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<apply-to-tagged>`](fn-apply-to-tagged)                                         |
| `<tag-prefix-cond>`                 | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<apply-to-tagged-begin>`](fn-apply-to-tagged-begin)                             |
| `<tag-subthread>`                   | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tag-subtree>`](fn-toggle-tag-subtree)                                   |
| `<tag-thread>`                      | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<toggle-tag-tree>`](fn-toggle-tag-tree)                                         |
| `<toggle-active>`                   | [{bdg-info}`autocrypt`](menu-autocrypt)                     | {bdg-warning-line}`Renamed to:` [`<toggle-enabled>`](fn-toggle-enabled)                                           |
| `<toggle-autocrypt-enabled>`        | [{bdg-info}`autocrypt`](menu-autocrypt)                     | {bdg-warning-line}`Renamed to:` [`<toggle-enabled>`](fn-toggle-enabled)                                           |
| `<toggle-autocrypt-prefer-encrypt>` | [{bdg-info}`autocrypt`](menu-autocrypt)                     | {bdg-warning-line}`Renamed to:` [`<toggle-prefer-encrypt>`](fn-toggle-prefer-encrypt)                             |
| `<toggle-new>`                      | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<toggle-new-flag>`](fn-toggle-new-flag)                                         |
| `<toggle-quoted>`                   | [{bdg-info}`pager`](menu-pager)                             | {bdg-warning-line}`Renamed to:` [`<toggle-quoted-text>`](fn-toggle-quoted-text)                                   |
| `<toggle-read>`                     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<toggle-read-messages>`](fn-toggle-read-messages)                               |
| `<toggle-write>`                    | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<toggle-mailbox-readonly>`](fn-toggle-mailbox-readonly)                         |
| `<top>`                             | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-first-entry>`](fn-select-first-entry)                                   |
| `<top-page>`                        | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<select-page-top>`](fn-select-page-top)                                         |
| `<uncatchup>`                       | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<nntp-mark-newsgroup-unread>`](fn-nntp-mark-newsgroup-unread)                   |
| `<undelete-entry>`                  | [{bdg-info}`alias`](menu-alias)                             | {bdg-warning-line}`Renamed to:` [`<undelete-alias>`](fn-undelete-alias)                                           |
| `<undelete-entry>`                  | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<undelete-attachment>`](fn-undelete-attachment)                                 |
| `<undelete-entry>`                  | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<undelete-message>`](fn-undelete-message)                                       |
| `<ungroup-attachment>`              | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<ungroup-attachments>`](fn-ungroup-attachments)                                 |
| `<verify-key>`                      | [{bdg-info}`pgp`](menu-pgp) [{bdg-info}`smime`](menu-smime) | {bdg-warning-line}`Renamed to:` [`<display-details>`](fn-display-details)                                         |
| `<vfolder-from-query>`              | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<vfolder-create-from-query>`](fn-vfolder-create-from-query)                     |
| `<vfolder-from-query-readonly>`     | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<vfolder-create-from-query-readonly>`](fn-vfolder-create-from-query-readonly)   |
| `<vfolder-window-backward>`         | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<vfolder-shift-window-back>`](fn-vfolder-shift-window-back)                     |
| `<vfolder-window-forward>`          | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<vfolder-shift-window-forward>`](fn-vfolder-shift-window-forward)               |
| `<vfolder-window-reset>`            | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<vfolder-reset-window>`](fn-vfolder-reset-window)                               |
| `<view-attach>`                     | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<display-attachment-default>`](fn-display-attachment-default)                   |
| `<view-file>`                       | [{bdg-info}`browser`](menu-browser)                         | {bdg-warning-line}`Renamed to:` [`<display-file>`](fn-display-file)                                               |
| `<view-mailcap>`                    | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<display-attachment-mailcap>`](fn-display-attachment-mailcap)                   |
| `<view-name>`                       | [{bdg-info}`pgp`](menu-pgp) [{bdg-info}`smime`](menu-smime) | {bdg-warning-line}`Renamed to:` [`<show-identity>`](fn-show-identity)                                             |
| `<view-pager>`                      | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<display-attachment-pager>`](fn-display-attachment-pager)                       |
| `<view-raw-message>`                | [{bdg-info}`index`](menu-index)                             | {bdg-warning-line}`Renamed to:` [`<edit-raw-message-readonly>`](fn-edit-raw-message-readonly)                     |
| `<view-text>`                       | [{bdg-info}`attach`](menu-attach)                           | {bdg-warning-line}`Renamed to:` [`<display-attachment-text>`](fn-display-attachment-text)                         |
| `<what-key>`                        | [{bdg-info}`generic`](menu-generic)                         | {bdg-warning-line}`Renamed to:` [`<view-keycodes>`](fn-view-keycodes)                                             |
| `<write-fcc>`                       | [{bdg-info}`compose`](menu-compose)                         | {bdg-warning-line}`Renamed to:` [`<save-message-copy>`](fn-save-message-copy)                                     |

```{toctree}
---
maxdepth: 1
hidden:
---
alias
attach
autocrypt
browser
compose
editor
fuzzy
generic
index2
list
pager
pgp
postpone
query
sidebar
smime
```

