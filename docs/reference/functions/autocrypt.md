---
title: Autocrypt Functions
description: Key bindings and functions for creating, deleting, and managing Autocrypt encryption accounts in NeoMutt
keywords: neomutt, functions, autocrypt, menu, bindings, keys, encryption, automatic encryption, create-account, delete-account, toggle-active, toggle-prefer-encrypt, key management
---

(menu-autocrypt)=
# Autocrypt Functions

The `autocrypt` menu controls the [Autocrypt Dialog](tour-autocrypt) where you can manage your encryption accounts.

:::{note}
Requires `autocrypt` support.<br>
Look for `+autocrypt` in the output of `neomutt -v`
:::

| Function                  | Default Keys | Description                                                 |
|---------------------------|--------------|-------------------------------------------------------------|
| `<create-account>`        | {kbd}`c`     | Create a new Autocrypt account                              |
| `<delete-account>`        | {kbd}`D`     | Delete the current account                                  |
| `<toggle-enabled>`        | {kbd}`a`     | Enable/disable the selected account                         |
| `<toggle-prefer-encrypt>` | {kbd}`p`     | Toggle the prefer-encrypt attribute of the selected account |

**Example**:

```neomuttrc
bind autocrypt c create-account
```

:::{seealso}
- {ref}`tour-autocrypt`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging)
- {ref}`howto-key-bindings`
:::

