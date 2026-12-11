---
title: Autocrypt Functions
description: Key bindings and functions for creating, deleting, and managing Autocrypt encryption accounts in NeoMutt
keywords: neomutt, functions, autocrypt, menu, bindings, keys, encryption, automatic encryption, create-account, delete-account, toggle-active, toggle-prefer-encrypt, key management
---

(menu-autocrypt)=
# Autocrypt Functions

Manage your Autocrypt encryption accounts.
You can create, delete, toggle, and set preferences for automatic email encryption keys.

Requires `autocrypt`

| Function                  | Default Keys | Description                                                 |
|---------------------------|--------------|-------------------------------------------------------------|
| `<create-account>`        | {kbd}`c`     | Create a new Autocrypt account                              |
| `<delete-account>`        | {kbd}`D`     | Delete the current account                                  |
| `<toggle-enabled>`        | {kbd}`a`     | Enable/disable the selected account                         |
| `<toggle-prefer-encrypt>` | {kbd}`p`     | Toggle the prefer-encrypt attribute of the selected account |

## Deprecated Names

| Old Name                            | Use this instead                                                 |
| -----------------------             | ---------------------------------------------------------------- |
| `<create-autocrypt-account>`        | {bdg-warning-line}`Renamed to:` <create-account>`                |
| `<delete-autocrypt-account>`        | {bdg-warning-line}`Renamed to:` <delete-account>`                |
| `<toggle-active>`                   | {bdg-warning-line}`Renamed to:` <toggle-enabled>`                |
| `<toggle-autocrypt-enabled>`        | {bdg-warning-line}`Renamed to:` <toggle-enabled>`                |
| `<toggle-autocrypt-prefer-encrypt>` | {bdg-warning-line}`Renamed to:` <toggle-prefer-encrypt>`         |

