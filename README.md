# AEGIS desktop

Windows client for [AEGIS Verdandi](https://aihria.eu), published by Daetis.

This repository contains the downloadable installer only. The application source and the API stay in a private repository.

## Download

[AEGIS 1.1.1 for Windows (64-bit)](https://github.com/DaveV01/aegis-desktop/releases/latest/download/AEGIS_1.1.1_x64-setup.exe)

| | |
| --- | --- |
| File | `AEGIS_1.1.1_x64-setup.exe` |
| Latest release tag | `v1.1.1-4391469` |
| Source revision | `439146969693f8b6268e8ba4e588fb126942b088` |
| SHA-256 | `70d283fbab73e77a6fe3ad4d70a87287cc2258698eec48167567a5f9efda5b37` |
| Publisher shown in the file properties | Daetis |
| Authenticode | Valid |
| Authenticode signer | `CN=DAETIS OÜ, O=DAETIS OÜ, L=Tallinn, C=EE` |

The publisher shown in the Windows file properties is Daetis. That name is not the cryptographic signer. Authenticode verification of this installer is Valid, and the signer is CN=DAETIS OÜ, O=DAETIS OÜ, L=Tallinn, C=EE.

[AEGIS 1.1.1 for macOS](https://github.com/DaveV01/aegis-desktop/releases/latest/download/AEGIS_1.1.1_universal.dmg)

| | |
| --- | --- |
| File | `AEGIS_1.1.1_universal.dmg` |
| Latest release tag | `v1.1.1-4391469` |
| Source revision | `439146969693f8b6268e8ba4e588fb126942b088` |
| SHA-256 | `76decc570f60d9e0e279a900296d7fdc3701e3d2a528a91f9b2e340492f2ef43` |
| Requirements | macOS 11 or later, Intel and Apple Silicon (universal binary) |
| Signature | Developer ID Application DAETIS OU (87F76592SQ), notarized by Apple |

This is the same online-only Verdandi client as the Windows installer. Open the `.dmg`, copy `AEGIS.app` to Applications, and open it.

## What this installer is

This is the online-only client. It is a desktop window around the AEGIS interface and connects to `https://aihria.eu`. It does not install PostgreSQL, Node, or the API, and it does not contain model keys.

Create an account in the app, then sign in. Projects and documents are stored on the service under that account.
