---
title: Compose Functions
description: Key bindings and functions for editing recipients, attachments, encryption, and sending email in the NeoMutt compose screen
keywords: neomutt, functions, compose, menu, bindings, keys, writing email, message editor, send-message, attach-file, edit-to, edit-subject, pgp-menu, smime-menu, postpone-message, attachments
---

(menu-compose)=
# Compose Functions

Prepare an email before sending it.
You can edit recipients, subject, and headers, attach files, configure encryption, and send or postpone the message.

OpCompose OpGeneric

## Attach Functions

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

## Deprecated Names

| Old Name                       | Use this instead                                                  |
| -----------------------        | ----------------------------------------------------------------  |
| `<attach-key>`                 | {bdg-warning-line}`Renamed to:` <attach-pgp-key>`                 |
| `<autocrypt-menu>`             | {bdg-warning-line}`Renamed to:` <view-autocrypt-options>`         |
| `<copy-file>`                  | {bdg-warning-line}`Renamed to:` <save-attachment>`                |
| `<display-toggle-weed>`        | {bdg-warning-line}`Renamed to:` <display-message-headers>`        |
| `<edit-description>`           | {bdg-warning-line}`Renamed to:` <edit-content-description>`       |
| `<edit-encoding>`              | {bdg-warning-line}`Renamed to:` <edit-content-transfer-encoding>` |
| `<edit-fcc>`                   | {bdg-warning-line}`Renamed to:` <edit-sent-mailbox>`              |
| `<edit-language>`              | {bdg-warning-line}`Renamed to:` <edit-content-language>`          |
| `<edit-mime>`                  | {bdg-warning-line}`Renamed to:` <edit-mime>`                      |
| `<edit-type>`                  | {bdg-warning-line}`Renamed to:` <edit-content-id>`                |
| `<filter-entry>`               | {bdg-warning-line}`Renamed to:` <filter-attachment>`              |
| `<ispell>`                     | {bdg-warning-line}`Renamed to:` <check-spelling>`                 |
| `<move-down>`                  | {bdg-warning-line}`Renamed to:` <move-attachment-down>`           |
| `<move-up>`                    | {bdg-warning-line}`Renamed to:` <move-attachment-up>`             |
| `<new-mime>`                   | {bdg-warning-line}`Renamed to:` <attach-new-mime>`                |
| `<pgp-menu>`                   | {bdg-warning-line}`Renamed to:` <view-pgp-options>`               |
| `<pipe-message>`               | {bdg-warning-line}`Renamed to:` <pipe-entry>`                     |
| `<preview-select-first-entry>` | {bdg-warning-line}`Renamed to:` <preview-scroll-home>`            |
| `<preview-select-last-entry>`  | {bdg-warning-line}`Renamed to:` <preview-scroll-end>`             |
| `<rename-attachment>`          | {bdg-warning-line}`Renamed to:` <edit-attachment-name>`           |
| `<rename-file>`                | {bdg-warning-line}`Renamed to:` <rename-file-on-disk>`            |
| `<smime-menu>`                 | {bdg-warning-line}`Renamed to:` <view-smime-options>`             |
| `<ungroup-attachment>`         | {bdg-warning-line}`Renamed to:` <ungroup-attachments>`            |
| `<view-attach>`                | {bdg-warning-line}`Renamed to:` <display-attachment-default>`     |
| `<view-mailcap>`               | {bdg-warning-line}`Renamed to:` <display-attachment-mailcap>`     |
| `<view-pager>`                 | {bdg-warning-line}`Renamed to:` <display-attachment-pager>`       |
| `<view-text>`                  | {bdg-warning-line}`Renamed to:` <display-attachment-text>`        |
| `<write-fcc>`                  | {bdg-warning-line}`Renamed to:` <save-message-copy>`              |

