---
title: S/MIME Functions
description: Key bindings and functions for selecting and verifying S/MIME certificates when encrypting or signing email in NeoMutt
keywords: neomutt, functions, smime, s/mime, menu, bindings, keys, encryption, certificates, signing, verify-key, view-name, certificate selection, digital signature
---

(menu-smime)=
# S/MIME Functions

The `smime` menu controls the [SMIME Certificate Selection Dialog](tour-smime).

| Function            | Default Keys | Description                              |
|---------------------|--------------|------------------------------------------|
| `<display-details>` | {kbd}`c`     | Display key/certificate info             |
| `<show-identity>`   | {kbd}`%`     | Show the identity of the key/certificate |

**Example**:

```neomuttrc
bind smime c display-details
```

:::{seealso}
- {ref}`tour-smime`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging)
- {ref}`howto-key-bindings`
:::

