---
title: Simple Pager Options
description: XXX
keywords: XXX
---

(ref-cfg-simple)=
# Simple Pager Options

(cfg-markers)=
## `$markers`

:Description: Display a `+` at the beginning of wrapped lines in the pager
:Type: [Boolean](type-bool)
:Default:
    ```neomuttrc
    set markers = yes
    ```

Controls the display of wrapped lines in the internal pager.
If set, a `+` marker is displayed at the beginning of wrapped lines.

:::{seealso}
{ref}`how-text-wrapping`, [`$smart_wrap`](cfg-smart-wrap)
:::

--------------------------------------------------------------------------------

(cfg-pager)=
## `$pager`

:Description: External command for viewing messages, or empty to use NeoMutt's
:Type: [Command (String)](type-string)
:Default: (empty)
    ```neomuttrc
    set pager = ""
    ```

Specify which pager to use for viewing messages.
When empty, NeoMutt will use the built-in pager, otherwise this option should specify the pathname of the external pager you would like to use.

Using an external pager may have some disadvantages: Additional keystrokes are necessary because you can't call NeoMutt functions directly from the pager, and screen resizes cause lines longer than the screen width to be badly formatted in the help menu.

--------------------------------------------------------------------------------

(cfg-pager-context)=
## `$pager_context`

:Description: Number of lines of overlap when changing pages in the pager
:Type: [Number](type-number)
:Notes: [Not Negative](type-general)
:Default:
    ```neomuttrc
    set pager_context = 0
    ```

Control the number of lines of context given when displaying the next or previous page in the internal pager.
By default, NeoMutt will display the line after the last one on the screen at the top of the next page (0 lines of context).

Also specify the amount of context given for search results.
If positive, this many lines will be given before a match, if 0, the match will be top-aligned.

--------------------------------------------------------------------------------

(cfg-search-context)=
## `$search_context`

:Description: Context to display around search matches
:Type: [Number](type-number)
:Notes: [Not Negative](type-general)
:Default:
    ```neomuttrc
    set search_context = 0
    ```

For the pager, this option specifies the number of lines shown before search results.
By default, search results will be top-aligned.

--------------------------------------------------------------------------------

(cfg-smart-wrap)=
## `$smart_wrap`

:Description: Wrap text at word boundaries
:Type: [Boolean](type-bool)
:Default:
    ```neomuttrc
    set smart_wrap = yes
    ```

Controls the display of lines longer than the screen width in the internal pager.
If _set_, long lines are wrapped at a word boundary.
If _unset_, lines are simply wrapped at the screen edge.

:::{seealso}
{ref}`how-text-wrapping`, [`$markers`](cfg-markers)
:::

--------------------------------------------------------------------------------

(cfg-tilde)=
## `$tilde`

:Description: Display `~` in the pager after the end of the email
:Type: [Boolean](type-bool)
:Default:
    ```neomuttrc
    set tilde = no
    ```

When _set_, the internal-pager will pad blank lines to the bottom of the screen with a tilde (`~`).

:::{seealso}
{ref}`how-text-wrapping`
:::

--------------------------------------------------------------------------------

(cfg-wrap)=
## `$wrap`

:Description: Width to wrap text in the pager
:Type: [Number](type-number)
:Default:
    ```neomuttrc
    set wrap = 0
    ```

When set to a positive value, NeoMutt will wrap text at [`$wrap`](cfg-wrap) characters.
When set to a negative value, NeoMutt will wrap text so that there are [`$wrap`](cfg-wrap) characters of empty space on the right side of the terminal.
Setting it to zero makes NeoMutt wrap at the terminal width.

:::{seealso}
{ref}`how-text-wrapping`, [`$reflow_wrap`](cfg-reflow-wrap)
:::

