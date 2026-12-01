# AEGIS desktop

Windows client for [AEGIS Verdandi](https://aihria.eu), published by Daetis.

This repository contains the downloadable installer only. The application source and the API stay in a private repository.

## Download

[AEGIS 1.1.0 for Windows (64-bit)](https://github.com/DaveV01/aegis-desktop/releases/latest/download/AEGIS_1.1.0_x64-setup.exe)

| | |
| --- | --- |
| File | `AEGIS_1.1.0_x64-setup.exe` |
| Latest release tag | `v1.1.0-6ff2de7` |
| Source revision | `6ff2de74ea3c8ba206f76a4724203d6119a83607` |
| SHA-256 | `65d98ef734d91ed8421911de8ecfa391a65f46144279f696ef731068c6361e2c` |
| Publisher shown in the file properties | Daetis |
| Authenticode | Valid |
| Authenticode signer | `CN=DAETIS OÜ, O=DAETIS OÜ, L=Tallinn, C=EE` |

The publisher shown in the Windows file properties is Daetis. That name is not the cryptographic signer. Authenticode verification of this installer is Valid, and the signer is CN=DAETIS OÜ, O=DAETIS OÜ, L=Tallinn, C=EE.

[AEGIS 1.1.0 for macOS](https://github.com/DaveV01/aegis-desktop/releases/latest/download/AEGIS_1.1.0_universal.dmg)

| | |
| --- | --- |
| File | `AEGIS_1.1.0_universal.dmg` |
| Latest release tag | `v1.1.0-6ff2de7` |
| Source revision | `6ff2de74ea3c8ba206f76a4724203d6119a83607` |
| SHA-256 | `57e4bcbf89f528b85bd1c8114dcc80f2a799781fc49fe1ba5e9a19b375663b99` |
| Requirements | macOS 11 or later, Intel and Apple Silicon (universal binary) |
| Signature | Developer ID Application DAETIS OU (87F76592SQ), notarized by Apple |

This is the same online-only Verdandi client as the Windows installer. Open the `.dmg`, copy `AEGIS.app` to Applications, and open it.

## What this installer is

This is the online-only client. It is a desktop window around the AEGIS interface and connects to `https://aihria.eu`. It does not install PostgreSQL, Node, or the API, and it does not contain model keys.

Create an account in the app, then sign in. Projects and documents are stored on the service under that account.
