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
| Latest release tag | `v1.1.0-6ff2de7` (file unchanged from `v1.1.0-e5fbd79`) |
| SHA-256 | `5c83dafd9eddbd5317a1ca4da06a3d5e519257ebb5f6ed5e11087f9b501b351c` |
| Requirements | macOS 11 or later, Intel and Apple Silicon (universal binary) |
| Signature | Developer ID Application, notarized and stapled by Apple |

This is the same online-only Verdandi client as the Windows installer. Open the `.dmg`, copy `AEGIS.app` to Applications, and open it.

## What this installer is

This is the online-only client. It is a desktop window around the AEGIS interface and connects to `https://aihria.eu`. It does not install PostgreSQL, Node, or the API, and it does not contain model keys.

Create an account in the app, then sign in. Projects and documents are stored on the service under that account.
