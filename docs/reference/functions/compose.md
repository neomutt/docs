---
title: Compose Functions
description: Key bindings and functions for editing recipients, attachments, encryption, and sending email in the NeoMutt compose screen
keywords: neomutt, functions, compose, menu, bindings, keys, writing email, message editor, send-message, attach-file, edit-to, edit-subject, pgp-menu, smime-menu, postpone-message, attachments
---

(menu-compose)=
# Compose Functions

The `compose` menu controls the [Compose Dialog](tour-compose).

Compose has three main panels.
- Message Envelope (`To:` address, `Subject: `, etc)
- Attachment List
- Mail Preview Area

The key bindings are divided up.
One table for each panel, plus one table for the email functions.

## Attach Functions

Add/remove/rearrange email attachments

:::{seealso}
{ref}`menu-generic` (Entry, Scrolling, Searching, Selection, Tagging, Tree)
:::

| Function                           | Default Keys                                          | Description                                                                                   | Inherited From                      |
|------------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------|
| `<attach-file>`                    | {kbd}`a`                                              | Attach files to this message                                                                  |                                     |
| `<attach-message>`                 | {kbd}`A`                                              | Attach messages to this message                                                               |                                     |
| `<attach-new-mime>`                | {kbd}`n`                                              | Compose new attachment using mailcap entry                                                    |                                     |
| `<attach-news-message>`            |                                                       | Attach news articles to this message                                                          |                                     |
| `<attach-pgp-key>`                 | {kbd}`Alt-k`                                          | Attach a PGP public key                                                                       |                                     |
| `<detach-file>`                    | {kbd}`D`                                              | Delete the current entry                                                                      |                                     |
| `<display-attachment-default>`     | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>` | Display the attachment using built-in MIME handling or mailcap                                |                                     |
| `<display-attachment-mailcap>`     |                                                       | Display the attachment using a mailcap entry                                                  |                                     |
| `<display-attachment-pager>`       |                                                       | Display the attachment in the pager using a 'copiousoutput' mailcap entry                     |                                     |
| `<display-attachment-text>`        |                                                       | Display the attachment as raw text in the pager                                               |                                     |
| `<edit-attachment-name>`           | {kbd}`Ctrl-O`                                         | Rename the current attachment; does not rename the file on disk                               |                                     |
| `<edit-content-description>`       | {kbd}`d`                                              | Edit the 'Content-Description:' of the current attachment                                     |                                     |
| `<edit-content-id>`                | {kbd}`Alt-i`                                          | Edit the 'Content-ID:' of the current attachment                                              |                                     |
| `<edit-content-language>`          | {kbd}`Ctrl-L`                                         | Edit the 'Content-Language:' of the current attachment                                        |                                     |
| `<edit-content-transfer-encoding>` | {kbd}`Ctrl-E`                                         | Edit the 'Content-Transfer-Encoding:' of the current attachment                               |                                     |
| `<edit-content-type>`              | {kbd}`Ctrl-T`                                         | Edit the 'Content-Type:' of the current attachment                                            |                                     |
| `<edit-mime>`                      | {kbd}`m`                                              | Edit attachment using mailcap entry                                                           |                                     |
| `<filter-attachment>`              | {kbd}`F`                                              | Filter attachment through a shell command                                                     |                                     |
| `<get-attachment>`                 | {kbd}`G`                                              | Make a temporary copy of an attachment                                                        |                                     |
| `<group-alternatives>`             | {kbd}`&`                                              | Group tagged attachments into a new 'multipart/alternative'                                   |                                     |
| `<group-multilingual>`             | {kbd}`^`                                              | Group tagged attachments into a new 'multipart/multilingual'                                  |                                     |
| `<group-related>`                  | {kbd}`%`                                              | Group tagged attachments into a new 'multipart/related'                                       |                                     |
| `<move-attachment-down>`           | {kbd}`+`                                              | Move the current attachment down in the attachment list                                       |                                     |
| `<move-attachment-up>`             | {kbd}`-`                                              | Move the current attachment up in the attachment list                                         |                                     |
| `<pipe-entry>`                     | {kbd}`\|`                                             | Pipe the selected entry to a shell command                                                    | [{bdg-info}`generic`](menu-generic) |
| `<print-entry>`                    | {kbd}`l`                                              | Print the selected entry                                                                      | [{bdg-info}`generic`](menu-generic) |
| `<save-attachment>`                | {kbd}`C`                                              | Save message/attachment to a mailbox/file                                                     |                                     |
| `<toggle-disposition>`             | {kbd}`Ctrl-D`                                         | Toggle the 'Content-Disposition:' of the current attachment between 'inline' and 'attachment' |                                     |
| `<toggle-recode>`                  |                                                       | Toggle recoding of this attachment                                                            |                                     |
| `<toggle-tag>`                     | {kbd}`T`                                              | Tag/untag the selected entry                                                                  | [{bdg-info}`generic`](menu-generic) |
| `<toggle-unlink>`                  | {kbd}`u`                                              | Toggle whether to delete file after sending it                                                |                                     |
| `<ungroup-attachments>`            | {kbd}`#`                                              | Ungroup the children of the current 'multipart' attachment                                    |                                     |
| `<update-encoding>`                | {kbd}`U`                                              | Update an attachment's encoding info                                                          |                                     |

## Compose Functions

Check the spelling, send the email and other general email functions

:::{seealso}
- {ref}`menu-generic` (Dialog, Global)
:::

| Function                    | Default Keys  | Description                                             | Inherited From                      |
|-----------------------------|---------------|---------------------------------------------------------|-------------------------------------|
| `<check-spelling>`          | {kbd}`i`      | Check the spelling of the message                       |                                     |
| `<display-message-headers>` | {kbd}`h`      | Display the current message and toggle ignored headers  |                                     |
| `<edit-file>`               | {kbd}`Alt-e`  | Edit the file to be attached                            |                                     |
| `<edit-headers>`            | {kbd}`E`      | Edit this message with headers                          |                                     |
| `<edit-message>`            | {kbd}`e`      | Edit this message                                       |                                     |
| `<forget-passphrase>`       | {kbd}`Ctrl-F` | Wipe passphrases from memory                            | [{bdg-info}`generic`](menu-generic) |
| `<postpone-message>`        | {kbd}`P`      | Save this message as draft and leave the Compose Dialog |                                     |
| `<rename-file-on-disk>`     | {kbd}`R`      | Rename/move an attached file                            |                                     |
| `<save-message-copy>`       | {kbd}`w`      | Save a copy of this message to a mailbox                |                                     |
| `<send-message>`            | {kbd}`y`      | Send this message                                       |                                     |

## Envelope Functions

Change the addresses, subject, encryption settings

| Function                   | Default Keys | Description                                             | Inherited From |
|----------------------------|--------------|---------------------------------------------------------|----------------|
| `<edit-bcc>`               | {kbd}`b`     | Edit the 'Bcc:' address list                            |                |
| `<edit-cc>`                | {kbd}`c`     | Edit the 'Cc:' address list                             |                |
| `<edit-followup-to>`       |              | Edit the 'Followup-To:' newsgroups list (NNTP only)     |                |
| `<edit-from>`              | {kbd}`Alt-f` | Edit the 'From:' address                                |                |
| `<edit-newsgroups>`        |              | Edit the newsgroups list (NNTP only)                    |                |
| `<edit-reply-to>`          | {kbd}`r`     | Edit the 'Reply-to:' address                            |                |
| `<edit-sent-mailbox>`      | {kbd}`f`     | Choose the mailbox where the sent message will be saved |                |
| `<edit-subject>`           | {kbd}`s`     | Edit the 'Subject:' of this message                     |                |
| `<edit-to>`                | {kbd}`t`     | Edit the 'To:' address list                             |                |
| `<edit-x-comment-to>`      |              | Edit the 'X-Comment-To:' field (NNTP only)              |                |
| `<view-autocrypt-options>` | {kbd}`o`     | Show Autocrypt options                                  |                |
| `<view-pgp-options>`       | {kbd}`p`     | Show PGP options                                        |                |
| `<view-smime-options>`     | {kbd}`S`     | Show S/MIME options                                     |                |

## Preview Functions

Scroll through the email preview

| Function                     | Default Keys      | Description                            | Inherited From |
|------------------------------|-------------------|----------------------------------------|----------------|
| `<preview-scroll-end>`       |                   | Scroll to the bottom in the preview    |                |
| `<preview-scroll-half-down>` |                   | Scroll down half a page in the preview |                |
| `<preview-scroll-half-up>`   |                   | Scroll up half a page in the preview   |                |
| `<preview-scroll-home>`      |                   | Scroll to the top in the preview       |                |
| `<preview-scroll-line-down>` |                   | Scroll down one line in the preview    |                |
| `<preview-scroll-line-up>`   |                   | Scroll up one line in the preview      |                |
| `<preview-scroll-page-down>` | {kbd}`<PageDown>` | Scroll down one page in the preview    |                |
| `<preview-scroll-page-up>`   | {kbd}`<PageUp>`   | Scroll up one page in the preview      |                |


**Examples**:

```neomuttrc
bind compose a          attach-file
bind compose i          check-spelling
bind compose c          edit-cc
bind compose <PageDown> preview-scroll-page-down
```

:::{seealso}
- {ref}`tour-compose`
- {ref}`menu-generic` (Dialog, Entry, Global, Scrolling, Searching, Selection, Tagging, Tree)
- {ref}`howto-key-bindings`
:::

