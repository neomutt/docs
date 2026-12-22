---
title: Build-Time Features
description: How NeoMutt's optional features are selected when it is built and how to inspect the features available in your copy
keywords: neomutt, build, compile options, features, configure, dependencies, capabilities
diataxis_type: explanation
---

(exp-build-time-features)=
# Build-Time Features

NeoMutt can be built with different features depending on the libraries and system facilities available, and on the choices made by the person building it.
These choices are made at build time: they cannot be changed by editing your configuration file or by running a different command-line option.

The `Compile options` section of `neomutt -v` reports the features and capabilities included in the executable.
The names shown there are:

| Option         | Description                                                                                     |
|----------------|-------------------------------------------------------------------------------------------------|
| `autocrypt`    | Autocrypt support for automatic OpenPGP key exchange and encryption                             |
| `fcntl`        | Uses `fcntl()` for locking files                                                                |
| `flock`        | Uses `flock()` for locking files                                                                |
| `fmemopen`     | Uses in-memory files instead of temporary files in some operations, which can speed up searches |
| `futimens`     | Availability of `futimens()` for setting file timestamps                                        |
| `getaddrinfo`  | Availability of `getaddrinfo()` for resolving network addresses                                 |
| `gnutls`       | TLS support using the GnuTLS library                                                            |
| `gpgme`        | Cryptography support using the GPGME library                                                    |
| `gsasl`        | GNU SASL library support for network authentication                                             |
| `gss`          | GSSAPI authentication support                                                                   |
| `hcache`       | Header caching support                                                                          |
| `homespool`    | Support for a mail spool located in the user's home directory                                   |
| `idn`          | Internationalized domain name support                                                           |
| `inotify`      | Linux file-system monitoring support                                                            |
| `locales_hack` | Locale compatibility fix                                                                        |
| `lua`          | Lua scripting support                                                                           |
| `nls`          | Native Language Support (translations)                                                          |
| `notmuch`      | Notmuch mail indexing and search integration                                                    |
| `openssl`      | TLS support using the OpenSSL library                                                           |
| `pcre2`        | PCRE2 regular-expression support                                                                |
| `pgp`          | Classic PGP cryptography support                                                                |
| `regex`        | System regular-expression support when PCRE2 is not used                                        |
| `sasl`         | Cyrus SASL library support for network authentication                                           |
| `smime`        | Classic S/MIME cryptography support                                                             |
| `sqlite`       | SQLite database support                                                                         |
| `truecolor`    | 24-bit terminal colour support                                                                  |

Some entries represent system capabilities detected during configuration, rather than a feature that can be independently selected.
For example, `fcntl` and `flock` identify the file-locking method in use.
The `pcre2` and `regex` entries are alternatives; only the selected regular-expression implementation is listed.

## Checking Your NeoMutt

Run `neomutt -v` in a terminal and find the `Compile options` section.
A `+` before an option name means that feature or capability is present in your executable; `-` means it is not.
For example:

```text
Compile options:
  +autocrypt  +gpgme  -lua  +notmuch
```

This example has Autocrypt, GPGME, and Notmuch support, but not Lua support.
If you need a feature marked `-`, use a NeoMutt package or build that includes it.
Some features also require external libraries or separate configuration; their presence does not necessarily mean they are enabled in your personal NeoMutt configuration.

