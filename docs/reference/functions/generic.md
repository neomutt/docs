---
title: Generic Functions
description: Common key bindings for scrolling, searching, tagging, and navigation inherited by all NeoMutt menus
keywords: neomutt, functions, generic, menu, bindings, keys, scrolling, searching, tagging, navigation, inherited, select-entry, next-page, previous-page, enter-command, tag-entry
---

(menu-generic)=
# Generic Functions

The `generic` menu is special.
It's a base menu for all the Dialogs.
It is not used by the `editor` or `fuzzy` menus.

A keybinding created in `generic` will be available in all Dialogs.
However, any keybindings in a **specific** menu will take priority.

**Example**:

```neomuttrc
bind generic j select-first-entry
bind index   j select-next-new-entry
```

The config order doesn't matter.<br>
Pressing {kbd}`j` in the Index Dialog will call `<select-next-new-entry>`.<br>
However, {kbd}`j` in the Alias Dialog will call `<select-first-entry>`.

The functions are grouped for clarity.

(menu-generic-dialog)=
## Dialog

Functions for leaving a Dialog.

| Function | Default Keys | Description           |
|----------|--------------|-----------------------|
| `<exit>` |              | Exit a menu           |
| `<quit>` | {kbd}`q`     | Save changes and quit |

**Example**:

```neomuttrc
bind generic q quit
```

(menu-generic-entry)=
## Entry

Common actions.

| Function        | Default Keys | Description                                |
|-----------------|--------------|--------------------------------------------|
| `<pipe-entry>`  |              | Pipe the selected entry to a shell command |
| `<print-entry>` |              | Print the selected entry                   |

**Example**:

```neomuttrc
bind generic p pipe-entry
```

(menu-generic-global)=
## Global

These functions are available to every Dialog but act on NeoMutt.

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

**Example**:

```neomuttrc
bind generic ? display-help
```

(menu-generic-scrolling)=
## Scrolling

Move the view, e.g. Page Down.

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

:::{note}
Moving the view may cause the selection to change
:::

**Example**:

```neomuttrc
bind generic ] scroll-half-down
```

(menu-generic-searching)=
## Searching

Search the text or list items

| Function            | Default Keys | Description                                 |
|---------------------|--------------|---------------------------------------------|
| `<search-backward>` | {kbd}`Alt-/` | Search backward for a regular expression    |
| `<search-forward>`  | {kbd}`/`     | Search forward for a regular expression     |
| `<search-next>`     | {kbd}`n`     | Search for next match                       |
| `<search-previous>` |              | Search for next match in opposite direction |

**Example**:

```neomuttrc
bind generic / search-forward
```

(menu-generic-selection)=
## Selection

Change the selection, e.g. Select First Entry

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

:::{note}
Changing the selection may change the view
:::

**Example**:

```neomuttrc
bind generic L select-page-bottom
```

(menu-generic-tagging)=
## Tagging

Select multiple items in a list to work on

| Function                  | Default Keys | Description                                                                                           |
|---------------------------|--------------|-------------------------------------------------------------------------------------------------------|
| `<apply-to-tagged-begin>` |              | Apply the next function to the tagged entries or skip to `<apply-to-tagged-end>` if nothing is tagged |
| `<apply-to-tagged-end>`   |              | End marker for `<apply-to-tagged-begin>`                                                              |
| `<apply-to-tagged>`       | {kbd}`;`     | Apply the next function to the tagged entries                                                         |
| `<tag-pattern>`           |              | Tag entries matching a pattern                                                                        |
| `<toggle-tag>`            | {kbd}`t`     | Tag/untag the selected entry                                                                          |
| `<untag-pattern>`         |              | Untag entries matching a pattern                                                                      |

**Example**:

```neomuttrc
bind generic t toggle-tag
```

(menu-generic-tree)=
## Tree

Select or manipulate the items in a tree list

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

**Example**:

```neomuttrc
bind generic F fold-all-trees
```

(menu-generic-view)=
## View

Manipulate the view, e.g. Limit the visible entries

| Function                 | Default Keys | Description                             |
|--------------------------|--------------|-----------------------------------------|
| `<limit-entries>`        |              | Show only entries matching a pattern    |
| `<show-limit>`           |              | Show the currently active limit pattern |
| `<sort-entries-reverse>` |              | Sort entries in reverse order           |
| `<sort-entries>`         |              | Sort entries                            |

**Example**:

```neomuttrc
bind generic l limit-entries
```

