---
title: Generic Functions
description: Common key bindings for scrolling, searching, tagging, and navigation inherited by all NeoMutt menus
keywords: neomutt, functions, generic, menu, bindings, keys, scrolling, searching, tagging, navigation, inherited, select-entry, next-page, previous-page, enter-command, tag-entry
---

(menu-generic)=
# Generic Functions

Not a menu itself, but provides common functions — such as scrolling, searching, and tagging — that are inherited by all other menus (except pager and editor).

The **generic** menu is not a real menu, but specifies common functions (such as
movement) available in all menus except for **pager** and **editor**. Changing
settings for this menu will affect the default bindings for all menus (except as
noted).

## Dialog

| Function | Default Keys | Description           |
|----------|--------------|-----------------------|
| `<exit>` |              | Exit a menu           |
| `<quit>` | {kbd}`q`     | Save changes and quit |

## Entry

| Function        | Default Keys | Description                                |
|-----------------|--------------|--------------------------------------------|
| `<pipe-entry>`  |              | Pipe the selected entry to a shell command |
| `<print-entry>` |              | Print the selected entry                   |

## Global

| Function              | Default Keys  | Description                                    |
|-----------------------|---------------|------------------------------------------------|
| `<check-stats>`       |               | Calculate message statistics for all mailboxes |
| `<display-help>`      | {kbd}`?`      | Display the help screen                        |
| `<display-log>`       |               | Display log and debug messages                 |
| `<forget-passphrase>` |               | Wipe passphrases from memory                   |
| `<redraw-screen>`     | {kbd}`Ctrl-L` | Clear and redraw the screen                    |
| `<run-command>`       | {kbd}`:`      | Execute a NeoMutt command                      |
| `<run-shell-command>` | {kbd}`!`      | Execute an external command in a subshell      |
| `<show-version>`      | {kbd}`V`      | Show the NeoMutt version number and date       |
| `<view-keycodes>`     |               | Show the keycodes for key presses              |

## Scrolling

| Function                       | Default Keys                                | Description                                    |
|--------------------------------|---------------------------------------------|------------------------------------------------|
| `<scroll-end>`                 |                                             | Scroll to the bottom                           |
| `<scroll-half-down>`           | {kbd}`]`                                    | Scroll down half a page                        |
| `<scroll-half-up>`             | {kbd}`[`                                    | Scroll up half a page                          |
| `<scroll-home>`                |                                             | Scroll to the top                              |
| `<scroll-line-down>`           | {kbd}`>`                                    | Scroll down one line                           |
| `<scroll-line-up>`             | {kbd}`<`                                    | Scroll up one line                             |
| `<scroll-page-down>`           | {kbd}`<PageDown>`, {kbd}`<Right>`, {kbd}`z` | Scroll down one page                           |
| `<scroll-page-up>`             | {kbd}`<PageUp>`, {kbd}`<Left>`, {kbd}`Z`    | Scroll up one page                             |
| `<scroll-selection-to-bottom>` |                                             | Scroll the selection to the bottom of the page |
| `<scroll-selection-to-middle>` |                                             | Scroll the selection to the middle of the page |
| `<scroll-selection-to-top>`    |                                             | Scroll the selection to the top of the page    |

## Searching

| Function            | Default Keys | Description                                 |
|---------------------|--------------|---------------------------------------------|
| `<search-backward>` | {kbd}`Alt-/` | Search backward for a regular expression    |
| `<search-forward>`  | {kbd}`/`     | Search forward for a regular expression     |
| `<search-next>`     | {kbd}`n`     | Search for next match                       |
| `<search-previous>` |              | Search for next match in opposite direction |

## Selection

| Function                   | Default Keys                                          | Description                                |
|----------------------------|-------------------------------------------------------|--------------------------------------------|
| `<activate-entry>`         | {kbd}`<Enter>`, {kbd}`<Return>`, {kbd}`<KeypadEnter>` | Activate the selected entry                |
| `<select-entry-by-number>` |                                                       | Select an entry by its index number        |
| `<select-first-entry>`     | {kbd}`<Home>`, {kbd}`=`                               | Select the first entry                     |
| `<select-last-entry>`      | {kbd}`<End>`, {kbd}`\*`                               | Select the last entry                      |
| `<select-next-entry>`      | {kbd}`<Down>`, {kbd}`j`                               | Select the next entry                      |
| `<select-page-bottom>`     | {kbd}`L`                                              | Select the entry at the bottom of the page |
| `<select-page-middle>`     | {kbd}`M`                                              | Select the entry in the middle of the page |
| `<select-page-top>`        | {kbd}`H`                                              | Select the entry at the top of the page    |
| `<select-previous-entry>`  | {kbd}`<Up>`, {kbd}`k`                                 | Select the previous entry                  |

## Tagging

| Function                  | Default Keys | Description                                                                                           |
|---------------------------|--------------|-------------------------------------------------------------------------------------------------------|
| `<apply-to-tagged>`       | {kbd}`;`     | Apply the next function to the tagged entries                                                         |
| `<apply-to-tagged-begin>` |              | Apply the next function to the tagged entries or skip to `<apply-to-tagged-end>` if nothing is tagged |
| `<apply-to-tagged-end>`   |              | End marker for `<apply-to-tagged-begin>`                                                              |
| `<tag-pattern>`           |              | Tag entries matching a pattern                                                                        |
| `<toggle-tag>`            | {kbd}`t`     | Tag/untag the selected entry                                                                          |
| `<untag-pattern>`         |              | Untag entries matching a pattern                                                                      |

## Tree

| Function                     | Default Keys | Description                         |
|------------------------------|--------------|-------------------------------------|
| `<fold-all-trees>`           |              | Collapse all trees                  |
| `<fold-tree>`                |              | Collapse the current tree           |
| `<select-next-subtree>`      |              | Select the next subtree             |
| `<select-next-tree>`         |              | Select the next tree                |
| `<select-previous-subtree>`  |              | Select the previous subtree         |
| `<select-previous-tree>`     |              | Select the previous tree            |
| `<select-tree-parent-entry>` |              | Select the parent entry in the tree |
| `<select-tree-root-entry>`   |              | Select the root entry of the tree   |
| `<toggle-all-trees>`         |              | Collapse/expand all trees           |
| `<toggle-tag-subtree>`       |              | Tag/untag the current subtree       |
| `<toggle-tag-tree>`          |              | Tag/untag the current tree          |
| `<toggle-tree>`              |              | Collapse/expand the current tree    |
| `<unfold-all-trees>`         |              | Expand all trees                    |
| `<unfold-tree>`              |              | Expand the current tree             |

## View

| Function                 | Default Keys | Description                             |
|--------------------------|--------------|-----------------------------------------|
| `<limit-entries>`        |              | Show only entries matching a pattern    |
| `<show-limit>`           |              | Show the currently active limit pattern |
| `<sort-entries>`         |              | Sort entries                            |
| `<sort-entries-reverse>` |              | Sort entries in reverse order           |

## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<bottom-page>`         | {bdg-warning-line}`Renamed to:` <select-page-bottom>`            |
| `<current-bottom>`      | {bdg-warning-line}`Renamed to:` <scroll-selection-to-bottom>`    |
| `<current-middle>`      | {bdg-warning-line}`Renamed to:` <scroll-selection-to-middle>`    |
| `<current-top>`         | {bdg-warning-line}`Renamed to:` <scroll-selection-to-top>`       |
| `<end-cond>`            | {bdg-warning-line}`Renamed to:` <apply-to-tagged-end>`           |
| `<enter-command>`       | {bdg-warning-line}`Renamed to:` <run-command>`                   |
| `<error-history>`       | {bdg-warning-line}`Renamed to:` <display-log>`                   |
| `<first-entry>`         | {bdg-warning-line}`Renamed to:` <select-first-entry>`            |
| `<half-down>`           | {bdg-warning-line}`Renamed to:` <scroll-half-down>`              |
| `<half-up>`             | {bdg-warning-line}`Renamed to:` <scroll-half-up>`                |
| `<help>`                | {bdg-warning-line}`Renamed to:` <display-help>`                  |
| `<jump>`                | {bdg-warning-line}`Renamed to:` <select-entry-by-number>`        |
| `<last-entry>`          | {bdg-warning-line}`Renamed to:` <select-last-entry>`             |
| `<middle-page>`         | {bdg-warning-line}`Renamed to:` <select-page-middle>`            |
| `<next-entry>`          | {bdg-warning-line}`Renamed to:` <select-next-entry>`             |
| `<next-line>`           | {bdg-warning-line}`Renamed to:` <scroll-line-down>`              |
| `<next-page>`           | {bdg-warning-line}`Renamed to:` <scroll-page-down>`              |
| `<previous-entry>`      | {bdg-warning-line}`Renamed to:` <select-previous-entry>`         |
| `<previous-line>`       | {bdg-warning-line}`Renamed to:` <scroll-line-up>`                |
| `<previous-page>`       | {bdg-warning-line}`Renamed to:` <scroll-page-up>`                |
| `<refresh>`             | {bdg-warning-line}`Renamed to:` <redraw-screen>`                 |
| `<search-opposite>`     | {bdg-warning-line}`Renamed to:` <search-previous>`               |
| `<search-reverse>`      | {bdg-warning-line}`Renamed to:` <search-backward>`               |
| `<search>`              | {bdg-warning-line}`Renamed to:` <search-forward>`                |
| `<select-entry>`        | {bdg-warning-line}`Renamed to:` <activate-entry>`                |
| `<shell-escape>`        | {bdg-warning-line}`Renamed to:` <run-shell-command>`             |
| `<show-log-messages>`   | {bdg-warning-line}`Renamed to:` <display-log>`                   |
| `<tag-entry>`           | {bdg-warning-line}`Renamed to:` <toggle-tag>`                    |
| `<tag-prefix-cond>`     | {bdg-warning-line}`Renamed to:` <apply-to-tagged-begin>`         |
| `<tag-prefix>`          | {bdg-warning-line}`Renamed to:` <apply-to-tagged>`               |
| `<top-page>`            | {bdg-warning-line}`Renamed to:` <select-page-top>`               |
| `<what-key>`            | {bdg-warning-line}`Renamed to:` <view-keycodes>`                 |

