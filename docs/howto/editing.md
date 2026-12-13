---
title: Edit Input Fields
description: Use NeoMutt's built-in line editor for prompts, with Emacs-style keys, tab completion, and persistent history
keywords: editor, line editor, emacs, keybindings, completion, history, input, editing, tab completion, history_file, save_history, kill-line, bind editor, external editor, word case
---

# Edit Input Fields

## Overview

NeoMutt has a built-in line editor for inputting text wherever you type at a prompt — for example, email addresses in header fields, filenames, search patterns, and command lines.
The key bindings follow Emacs conventions.

## Key Bindings

### Movement

| Key                             | Function                                  | Description                   |
|---------------------------------|-------------------------------------------|-------------------------------|
| {kbd}`Ctrl-A` or {kbd}`<Home>`  | [`<move-line-start>`](fn-move-line-start) | Move to the start of the line |
| {kbd}`Ctrl-E` or {kbd}`<End>`   | [`<move-line-end>`](fn-move-line-end)     | Move to the end of the line   |
| {kbd}`Ctrl-B` or {kbd}`<Left>`  | [`<move-char-left>`](fn-move-char-left)   | Move back one character       |
| {kbd}`Ctrl-F` or {kbd}`<Right>` | [`<move-char-right>`](fn-move-char-right) | Move forward one character    |
| {kbd}`Alt-B`                    | [`<move-word-left>`](fn-move-word-left)   | Move back one word            |
| {kbd}`Alt-F`                    | [`<move-word-right>`](fn-move-word-right) | Move forward one word         |

### Deletion

| Key                              | Function                                            | Description                            |
|----------------------------------|-----------------------------------------------------|----------------------------------------|
| {kbd}`Ctrl-D` or {kbd}`<Delete>` | [`<delete-next-char>`](fn-delete-next-char)         | Delete the character under the cursor  |
| {kbd}`<delete-prev-char>`        | [`<delete-prev-char>`](fn-delete-prev-char)         | Delete the character before the cursor |
| {kbd}`Ctrl-K`                    | [`<delete-to-line-end>`](fn-delete-to-line-end)     | Delete to the end of the line          |
| {kbd}`Ctrl-U`                    | [`<delete-to-line-start>`](fn-delete-to-line-start) | Delete the entire line                 |
| {kbd}`Ctrl-W`                    | [`<delete-prev-word>`](fn-delete-prev-word)         | Delete the word before the cursor      |
| {kbd}`Alt-d`                     | [`<delete-to-word-end>`](fn-delete-to-word-end)     | Delete to the end of the word          |

### Word Case

| Key          | Function                                  | Description                |
|--------------|-------------------------------------------|----------------------------|
| {kbd}`Alt-u` | [`<uppercase-word>`](fn-uppercase-word)   | Convert word to upper case |
| {kbd}`Alt-l` | [`<lowercase-word>`](fn-lowercase-word)   | Convert word to lower case |
| {kbd}`Alt-c` | [`<capitalize-word>`](fn-capitalize-word) | Capitalize the word        |

### Miscellaneous

| Key             | Function                                  | Description                        |
|-----------------|-------------------------------------------|------------------------------------|
| {kbd}`Ctrl-V`   | [`<quote-next-char>`](fn-quote-next-char) | Quote (escape) the next typed key  |
| {kbd}`Ctrl-G`   | n/a                                       | Abort the current prompt or action |
| {kbd}`<Return>` | n/a                                       | Confirm / finish editing           |

## Tab Completion

Press {kbd}`<Tab>` to trigger completion.
What gets completed depends on context:

- **Filenames** — completes paths in the filesystem
- **Aliases** — completes known address aliases
- **Labels** — completes mailbox labels

Press {kbd}`Ctrl-T` to run an address query (using [`$query_command`](cfg-query-command)) and complete from the results.

## History Navigation

NeoMutt keeps a separate history list for each input category (addresses, filenames, patterns, shell commands, mailboxes, config commands, and everything else).
The number of history entries is controlled by [`$history`](cfg-history).

| Key           | Function                                                              | Description                             |
|---------------|-----------------------------------------------------------------------|-----------------------------------------|
| {kbd}`<Up>`   | [`<history-select-previous-entry>`](fn-history-select-previous-entry) | Recall the previous string from history |
| {kbd}`<Down>` | [`<history-select-next-entry>`](fn-history-select-next-entry)         | Recall the next string from history     |
| {kbd}`Ctrl-R` | [`<history-search>`](fn-history-search)                               | Search history using the current input  |

NeoMutt remembers what you were typing as you cycle through history, and wraps back to your original entry.

To make history persistent across sessions, set:

```neomuttrc
set history_file = ~/.config/neomutt/history
set save_history = 100
```

To remove all duplicate entries (not just consecutive ones):

```neomuttrc
set history_remove_dups
```

Entries starting with a space are silently ignored — useful in macros to avoid polluting history with transient values.

## Remapping Editor Keys

Use the [`:bind`](cmd-bind) command with the `editor` map to remap any function.
For example, to make {kbd}`<Delete>` behave like {kbd}`<delete-prev-char>` (deleting the character *before* the cursor instead of *under* it):

```neomuttrc
bind editor <delete> backspace
```

## Using an External Editor

Set [`$editor`](cfg-editor) to launch an external editor for composing message bodies:

```neomuttrc
set editor = "vim"
```

The built-in line editor is still used for all prompt fields (To, Subject, etc.).
The external editor is invoked only for the message body when composing.
