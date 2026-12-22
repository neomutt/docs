---
title: PGP Functions
description: Key bindings and functions for selecting and verifying PGP keys when encrypting or signing email in NeoMutt
keywords: neomutt, functions, pgp, menu, bindings, keys, encryption, signing, verify-key, view-name, public key, openpgp, key selection
---

(menu-pgp)=
# PGP Functions

The `pgp` menu controls the [PGP Key Selection Dialog](tour-pgp).

| Function            | Default Keys | Description                              |
|---------------------|--------------|------------------------------------------|
| `<display-details>` | {kbd}`c`     | Display key/certificate info             |
| `<show-identity>`   | {kbd}`%`     | Show the identity of the key/certificate |

**Example**:

```neomuttrc
bind pgp c display-details
```

:::{seealso}
- {ref}`tour-pgp`
- {ref}`menu-generic` (Dialog, Global, Scrolling, Searching, Selection, Tagging)
- {ref}`howto-key-bindings`
:::

