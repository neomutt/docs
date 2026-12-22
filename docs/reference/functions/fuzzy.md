---
title: Fuzzy Functions
description: Key bindings and functions for XXX
keywords: neomutt, functions, fuzzy, XXX
---

(menu-fuzzy)=
# Fuzzy Functions

The `fuzzy` menu controls the display of the Fuzzy Search.
It's combined with the `editor` menu.

| Function                  | Default Keys      | Description               |
|---------------------------|-------------------|---------------------------|
| `<scroll-page-down>`      | {kbd}`<PageDown>` | Scroll down one page      |
| `<scroll-page-up>`        | {kbd}`<PageUp>`   | Scroll up one page        |
| `<select-first-entry>`    | {kbd}`<Home>`     | Select the first entry    |
| `<select-last-entry>`     | {kbd}`<End>`      | Select the last entry     |
| `<select-next-entry>`     | {kbd}`<Down>`     | Select the next entry     |
| `<select-previous-entry>` | {kbd}`<Up>`       | Select the previous entry |

**Example**:

```neomuttrc
bind fuzzy <Home> select-first-entry
```

:::{seealso}
- {ref}`menu-editor`
- {ref}`howto-key-bindings`
:::

