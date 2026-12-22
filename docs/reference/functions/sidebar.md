---
title: Sidebar Functions
description: Key bindings and functions for navigating, opening, and searching mailboxes in the NeoMutt sidebar panel
keywords: neomutt, functions, sidebar, menu, bindings, keys, folder list, navigation panel, sidebar-open, sidebar-next, sidebar-prev, sidebar-toggle-visible, sidebar-start-search, mailbox list
---

(menu-sidebar)=
# Sidebar Functions

The `sidebar` menu controls the [Sidebar Panel](tour-sidebar).

Navigate the sidebar panel that lists your mailboxes.
You can move between mailboxes, open them, and toggle the sidebar's visibility.

| Function                               | Default Keys | Description                                                    |
|----------------------------------------|--------------|----------------------------------------------------------------|
| `<sidebar-activate-entry>`             |              | Open the highlighted mailbox                                   |
| `<sidebar-scroll-end>`                 |              | {bdg-warning-line}`Synonym for:` `<sidebar-select-last-entry>` |
| `<sidebar-scroll-half-down>`           |              | Scroll down half a page                                        |
| `<sidebar-scroll-half-up>`             |              | Scroll up half a page                                          |
| `<sidebar-scroll-home>`                |              | {bdg-warning-line}`Synonym for:` `<sidebar-select-first-entry` |
| `<sidebar-scroll-line-down>`           |              | Scroll down one line                                           |
| `<sidebar-scroll-line-up>`             |              | Scroll up one line                                             |
| `<sidebar-scroll-page-down>`           |              | Scroll down one page                                           |
| `<sidebar-scroll-page-up>`             |              | Scroll up one page                                             |
| `<sidebar-scroll-selection-to-bottom>` |              | Scroll the highlight to the bottom of the page                 |
| `<sidebar-scroll-selection-to-middle>` |              | Scroll the highlight to the middle of the page                 |
| `<sidebar-scroll-selection-to-top>`    |              | Scroll the highlight to the top of the page                    |
| `<sidebar-search>`                     |              | Fuzzy search the sidebar                                       |
| `<sidebar-select-entry-by-number>`     |              | Select a mailbox by its index number                           |
| `<sidebar-select-first-entry>`         |              | Highlight the first mailbox                                    |
| `<sidebar-select-last-entry>`          |              | Highlight the last mailbox                                     |
| `<sidebar-select-next-entry>`          |              | Highlight the next mailbox                                     |
| `<sidebar-select-next-new-entry>`      |              | Highlight the next mailbox with new mail                       |
| `<sidebar-select-page-bottom>`         |              | Highlight the mailbox at the bottom of the page                |
| `<sidebar-select-page-middle>`         |              | Highlight the mailbox in the middle of the page                |
| `<sidebar-select-page-top>`            |              | Highlight the mailbox at the top of the page                   |
| `<sidebar-select-previous-entry>`      |              | Highlight the previous mailbox                                 |
| `<sidebar-select-previous-new-entry>`  |              | Highlight the previous mailbox with new mail                   |
| `<sidebar-toggle-visible>`             |              | Show/hide the sidebar                                          |

**Example**:

```neomuttrc
bind sidebar <End> sidebar-scroll-end
```

:::{seealso}
- {ref}`tour-sidebar`
- {ref}`howto-key-bindings`
:::

