# Fortify

On-device Android APK protector and REPACK studio for Android 7.0–15 (API 24–36).

Fortify combines native C++ protection engines, DEX and string encryption, bytecode virtualization, Custom R8 renaming, independent ARSC and resource directory obfuscation, native runtime shielding, and an on-device APK editor in one Android app.

- **Website & Downloads:** [inmsuvo.github.io/fortify](https://www.google.com/search?q=https://inmsuvo.github.io/apk-fortify/)
- **Documentation:** [inmsuvo.github.io/fortify/docs](https://www.google.com/search?q=https://inmsuvo.github.io/apk-fortify/docs)
- **Releases:** [github.com/inmsuvo/fortify/releases](https://www.google.com/search?q=https://github.com/inmsuvo/apk-fortify/releases)
- **Community:** [t.me/apkfortify](https://www.google.com/search?q=https://t.me/apkfortify)

## Features

### Code & Bytecode Protection
- **Dex Guard** — Encrypts selected packages and loads them dynamically at runtime, with automatic main-DEX preservation for custom `Application` inheritance chains.
- **DEX Bytecode VM** — Virtualizes targeted packages, classes, or specific methods into a native interpreter.
- **String & Asset Encryption** — Encrypts hardcoded string literals in selected packages and seals bundled files under `assets/`.
- **Custom R8** — Configurable **Light**, **Balanced**, and **Aggressive** (package-path flattening) renaming with custom English or Unicode alphabets.
- **Control-Flow & Constant Obfuscation** — Injects non-foldable runtime opaque predicates, unreachable arithmetic loops, and masked integer constants.
- **Anti-JADX, ZIP Pseudo-Encryption & ELF Protection** — Hardens bytecode, archive structure, and bundled native `.so` libraries against static analysis.

### Resource Protection
- **ARSC Obfuscator** — Independently obfuscates resource type and key names inside `resources.arsc` with custom prefixes and keep lists.
- **Res Dir Obfuscator** — Independently remaps `res/` into custom Unicode directory names and filename charsets, with optional file-extension randomization and full `STORED` entry preservation for large APKs.

### Runtime Defense & Compatibility
- **Native Runtime Shield (RASP)** — Configurable Anti-Debug, Anti-Frida, Anti-Hook, Anti-Root, Anti-Emulator, Tamper Check, and native C++ **VPN / Proxy Detector**.
- **Hook Original Application** — Optionally injects runtime hooks directly into the target app's existing `Application` class without replacing `android:name` in `AndroidManifest.xml`.
- **Signing & Alignment** — Pure on-device V1, V2, and V3 APK signing with 4KB or 16KB page-aligned zipalign, plus fast Sign-Only mode.

### REPACK Studio
- Open and inspect APKs lazily on-device without extracting the entire archive.
- Browse and edit DEX/Smali, ARSC tables, XML files, native `.so` symbols, and string pools, then rebuild and sign directly on your phone.

## Download & Install

Grab the latest release from [GitHub Releases](https://www.google.com/search?q=https://github.com/inmsuvo/apk-fortify/releases/latest) or the [download page](https://www.google.com/search?q=https://inmsuvo.github.io/apk-fortify/%23download):

| Variant | Target Devices |
| --- | --- |
| `arm64-v8a` | Modern 64-bit Android phones and tablets (recommended) |
| `armeabi-v7a` | Older 32-bit ARM Android devices |
| `universal` | All ABIs bundled in a single APK |
| `x86_64` | 64-bit Android emulators and Chromebooks |
| `x86` | 32-bit Android emulators |

## Quick Start

1. Open **Target** and select an input APK, keystore (or built-in debug keystore), and target ABIs.
2. Open **Modules** and enable the protections you need. Do not overlap the same package across **Dex Guard**, **String Encryption**, and **DEX Bytecode VM**.
3. Tap **Protect APK** (or **Sign APK** with all modules off for Sign-Only mode).
4. Monitor progress in **Console**; protected APKs are saved to your device's `Downloads` folder.

For full module configuration details and troubleshooting, read the [Documentation](https://www.google.com/search?q=https://inmsuvo.github.io/apk-fortify/docs).

## Requirements

- Android 7.0 (API 24) or higher (tested up to Android 15 / API 36)
- Sufficient free storage for temporary APK repacking and output signing

## Notice

Fortify is intended solely for personal code protection and legitimate security hardening of applications you own or are authorized to protect. Unauthorized modification or redistribution of third-party software is strictly prohibited.
