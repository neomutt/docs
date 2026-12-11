---
title: S/MIME Functions
description: Key bindings and functions for selecting and verifying S/MIME certificates when encrypting or signing email in NeoMutt
keywords: neomutt, functions, smime, s/mime, menu, bindings, keys, encryption, certificates, signing, verify-key, view-name, certificate selection, digital signature
---

(menu-smime)=
# S/MIME Functions

Select an S/MIME certificate when encrypting or signing an email.
You can verify certificate details before choosing which one to use.

OpSmime OpGeneric

| Function            | Default Keys | Description                              |
|---------------------|--------------|------------------------------------------|
| `<display-details>` | {kbd}`c`     | Display key/certificate info             |
| `<show-identity>`   | {kbd}`%`     | Show the identity of the key/certificate |


## Deprecated Names

| Old Name                | Use this instead                                                 |
| ----------------------- | ---------------------------------------------------------------- |
| `<verify-key>`          | {bdg-warning-line}`Renamed to:` <display-details>`               |
| `<view-name>`           | {bdg-warning-line}`Renamed to:` <show-identity>`                 |

