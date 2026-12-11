---
title: Editor Functions
description: Key bindings and functions for the NeoMutt command-line editor including cursor movement, word editing, and tab completion
keywords: neomutt, functions, editor, menu, bindings, keys, text input, command line, cursor movement, tab completion, history, kill-word, backward-char, forward-char, line editing
---

(menu-editor)=
# Editor Functions

The text input line where you type responses to prompts.
It supports cursor movement, word editing, tab-completion and command history.

| Function                 | Default Keys                      | Description                                            | Readline Compatibility |
|--------------------------|-----------------------------------|--------------------------------------------------------|------------------------|
| `<capitalize-word>`      | {kbd}`Alt-c`                      | Capitalize the word in front of the cursor             | `<capitalize-word>`    |
| `<delete-line>`          |                                   | Delete all chars on the line                           | `<kill-whole-line>`    |
| `<delete-next-char>`     | {kbd}`<Delete>`, {kbd}`Ctrl-D`    | Delete the char under the cursor                       | `<delete-char>`        |
| `<delete-prev-char>`     | {kbd}`<Backspace>`, {kbd}`Ctrl-H` | Delete the char in front of the cursor                 | `<backspace>`          |
| `<delete-prev-word>`     | {kbd}`Ctrl-W`                     | Delete the word in front of the cursor                 | `<kill-word>`          |
| `<delete-to-line-end>`   | {kbd}`Ctrl-K`                     | Delete chars from the cursor to end of line            | `<kill-eol>`           |
| `<delete-to-line-start>` | {kbd}`Ctrl-U`                     | Delete chars from the cursor to beginning the line     | `<kill-line>`          |
| `<delete-to-word-end>`   | {kbd}`Alt-d`                      | Delete chars from the cursor to the end of the word    | `<kill-eow>`           |
| `<lowercase-word>`       | {kbd}`Alt-l`                      | Convert the word in front of the cursor to lower case  | `<downcase-word>`      |
| `<move-char-left>`       | {kbd}`<Left>`, {kbd}`Ctrl-B`      | Move the cursor one character to the left              | `<backward-char>`      |
| `<move-char-right>`      | {kbd}`<Right>`, {kbd}`Ctrl-F`     | Move the cursor one character to the right             | `<forward-char>`       |
| `<move-line-end>`        | {kbd}`<End>`, {kbd}`Ctrl-E`       | Move the cursor to the end of the line                 | `<eol>`                |
| `<move-line-start>`      | {kbd}`<Home>`, {kbd}`Ctrl-A`      | Move the cursor to the beginning of the line           | `<bol>`                |
| `<move-word-left>`       | {kbd}`Alt-b`                      | Move the cursor to the beginning of the word           | `<backward-word>`      |
| `<move-word-right>`      | {kbd}`Alt-f`                      | Move the cursor to the end of the word                 | `<forward-word>`       |
| `<quote-next-char>`      | {kbd}`Ctrl-V`                     | Quote the next typed key                               | `<quote-char>`         |
| `<transpose-chars>`      |                                   | Transpose character under cursor with the previous one | `<transpose-chars>`    |
| `<uppercase-word>`       | {kbd}`Alt-u`                      | Convert the word in front of the cursor to upper case  | `<upcase-word>`        |

## Misc Functions

| Function                          | Default Keys                      | Description                                            |
|-----------------------------------|-----------------------------------|--------------------------------------------------------|
| `<complete>`                      | {kbd}`<Tab>`                      | Auto-complete (general): aliases, mailboxes, files/dir |
| `<complete-mailbox>`              | {kbd}`<Space>`                    | Auto-complete from mailboxes with new mail             |
| `<complete-query>`                | {kbd}`Ctrl-T`                     | Auto-complete from alias query (external command)      |
| `<history-search>`                | {kbd}`Ctrl-R`                     | View the history list                                  |
| `<history-select-next-entry>`     | {kbd}`<Down>`, {kbd}`Ctrl-N`      | Select next newer entry in history list                |
| `<history-select-previous-entry>` | {kbd}`<Up>`, {kbd}`Ctrl-P`        | Select next older entry in history list                |
| `<redraw-screen>`                 | {kbd}`Ctrl-L`                     | Clear and redraw the screen                            |
| `<display-help>`                  | {kbd}`Alt-?`                      | Display the help screen                                |

## Deprecated Names

| Old Name          | Use this instead                                                 |
|-------------------|------------------------------------------------------------------|
| `<buffy-cycle>`   | {bdg-warning-line}`Renamed to:` <complete-mailbox>`              |
| `<help>`          | {bdg-warning-line}`Renamed to:` <display-help>`                  |
| `<history-down>`  | {bdg-warning-line}`Renamed to:` <history-select-next-entry>`     |
| `<history-up>`    | {bdg-warning-line}`Renamed to:` <history-select-previous-entry>` |
| `<mailbox-cycle>` | {bdg-warning-line}`Renamed to:` <complete-mailbox>`              |

