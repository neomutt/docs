---
title: PGP Functions
description: Key bindings and functions for selecting and verifying PGP keys when encrypting or signing email in NeoMutt
keywords: neomutt, functions, pgp, menu, bindings, keys, encryption, signing, verify-key, view-name, public key, openpgp, key selection
---

(menu-pgp)=
# PGP Functions

Select a PGP key when encrypting or signing an email.
You can verify key details before choosing which key to use.

OpPgp OpGeneric

| Function            | Default Keys | Description                              |
|---------------------|--------------|------------------------------------------|
| `<display-details>` | {kbd}`c`     | Display key/certificate info             |
| `<show-identity>`   | {kbd}`%`     | Show the identity of the key/certificate |


## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<verify-key>`          | {bdg-warning-line}`Renamed to:` <display-details>`               |
| `<view-name>`           | {bdg-warning-line}`Renamed to:` <show-identity>`                 |

