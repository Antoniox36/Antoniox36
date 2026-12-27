[← Back to profile](../README.md) · [Español](dexnova-es.md)

<img src="../assets/dexnova.png" width="72" alt="" />

# DexNova

An Android app built in Java with XML views. The catalog, favorites and team comparisons remain available offline.

## How a lookup works

| Operation | Design choice |
| --- | --- |
| Browse a region | Build an index on first use and reuse it throughout the session. |
| Revisit a record | Check Room before repeating a remote encounter request. |
| Save a favorite | Keep the variant identifier even when several forms share a species. |
| Compare a team | Group common weaknesses and prevent duplicate species. |

## Example with fictional data

Suppose **Blue Mist** and **Amber Mist** are variants of **Mist**. A user can bookmark the amber variant, but adding both to a team would duplicate the base species. The app uses distinct identifiers for those two operations.

This case study describes the architecture without distributing the catalog, third-party artwork or APK.
