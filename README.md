# Fortify

On-device Android APK protector, converter toolkit, and REPACK studio for Android 7.0–15 (API 24–36).

Fortify combines a unified native C++ protection runtime (`libFortify.so`), DEX & string encryption, bytecode virtualization (`DEX Bytecode VM` & `DEX VMPro`), Custom R8 renaming, independent Manifest/ARSC/resource directory obfuscation, native RASP & Secure Vault, on-device `APKS`/`AAB`/`Extractor`/`KeyStore` tools, and a lazy REPACK APK studio in one Android app.

- **Website & Downloads:** [inmsuvo.github.io/apk-fortify](https://inmsuvo.github.io/apk-fortify/)
- **Documentation:** [inmsuvo.github.io/apk-fortify/docs](https://inmsuvo.github.io/apk-fortify/docs)
- **Releases:** [github.com/inmsuvo/apk-fortify/releases](https://github.com/inmsuvo/apk-fortify/releases)
- **Community:** [t.me/apkfortify](https://t.me/apkfortify)

## Features

### Code & Bytecode Protection
- **Unified Native Runtime (`libFortify.so`)** — All native protection engines share a single hardened `.so` per ABI with one-time master key derivation and cached APK integrity verification for fast cold-start performance.
- **Dex Guard & DexGuard+** — Encrypts selected packages and loads them dynamically at runtime, with automatic main-DEX preservation for custom `Application` inheritance chains and **Triple APK Integrity** binding (`AndroidManifest.xml` + `classes.dex` + signing certificate).
- **DEX Bytecode VM & DEX VMPro** — Virtualizes targeted packages, classes, or specific methods (`Class#method`) into a hardened native C++ interpreter bound to APK integrity.
- **String & Asset Encryption** — Encrypts hardcoded string literals in selected packages and seals bundled files under `assets/` with transparent runtime decryption.
- **Custom R8** — Configurable **Light**, **Balanced**, and **Aggressive** (package-path flattening) renaming with one-tap `a-z`, `a-Z`, and Unicode `Symbols` presets plus `-keep` rules.
- **Control-Flow & Constants** — Injects non-foldable runtime opaque predicates, unreachable arithmetic loops, and XOR-masked integer constants.
- **Anti-Jadx, ZIP Pseudo-Encryption & ELF Protection** — Hardens bytecode, archive structure, and bundled native `.so` libraries against static analysis.

### Package & Resource Protection
- **Manifest Obfuscator** — Hardens `AndroidManifest.xml` against automated inspection tools.
- **ARSC Obfuscator** — Independently obfuscates resource type and key names inside `resources.arsc` with custom prefixes and keep lists.
- **Res Dir Obfuscator** — Independently remaps `res/` into custom Unicode directories (or APK root when left blank) with one-tap charset presets, `{RAN}` unique naming, optional file-extension randomization, AndroidX/Compose font preservation, and full `STORED` entry preservation.

### Runtime Defense & Compatibility
- **Runtime Shield (RASP)** — Pure native C++ Anti-Debug, Anti-Frida, Anti-Hook, Anti-Root, Anti-Emulator, Tamper Check, **Anti-MITM**, **Anti-Clone**, and **VPN / Proxy Detector**.
- **Secure Vault** — Transparently encrypts app-private files and `SharedPreferences` at runtime via native hooks and Java stream rewriters.
- **Hook Original Application** — Optionally injects runtime hooks directly into the target app's existing `Application` class without replacing `android:name` in `AndroidManifest.xml`.
- **Debugging (Crash Logger)** — Optional crash handler that copies stack traces to your clipboard for fast troubleshooting.

### Toolkit & REPACK Studio
- **KeyStore & Global Signing** — Generate `.p12`/`.jks` keystores and configure global V1/V2/V3 signing with 4KB or 16KB page-aligned zipalign (shared across Pack, APKS, AAB, and Repack), plus fast Sign-Only mode.
- **APKS & AAB Converters** — Merge split APK bundles (`.apks`, `.xapk`, `.apkm`) and convert Android App Bundles (`.aab`) into signed universal APKs directly on-device.
- **App Extractor** — Extract installed apps and split APKs straight from your phone.
- **REPACK Studio & MCP Server** — Open and inspect APKs lazily without full extraction; edit DEX/Smali, ARSC tables, XML files, native `.so` symbols, and string pools, or connect an AI client via the built-in MCP server, then rebuild and sign on-device.

## Download & Install

Grab the latest release from [GitHub Releases](https://github.com/inmsuvo/apk-fortify/releases/latest) or the [download page](https://inmsuvo.github.io/apk-fortify/#download):

| Variant | Target Devices |
| --- | --- |
| `arm64-v8a` | Modern 64-bit Android phones and tablets (recommended) |
| `armeabi-v7a` | Older 32-bit ARM Android devices |
| `universal` | All ABIs bundled in a single APK |
| `x86_64` | 64-bit Android emulators and Chromebooks |
| `x86` | 32-bit Android emulators |

## Quick Start

1. Open **KeyStore** if you want to generate or select a custom `.p12`/`.jks` keystore and configure V1/V2/V3 signing & 4KB/16KB alignment (or leave the built-in debug keystore active).
2. In **Pack → Target**, pick your input APK and target ABIs.
3. Switch to **Modules** and enable the protections you need. Do not overlap the same package across **Dex Guard / DexGuard+**, **String Encryption**, and **DEX Bytecode VM / DEX VMPro**.
4. For Pro code modules, leave **Token** unchecked for Free Mode (adds a 3-second launch notice banner) or check **Token** to use 1 token for a clean, banner-free APK, then tap **Protect APK** (or **Sign APK** with all modules off).
5. Monitor progress in **Console**; protected APKs are saved to your device's `Downloads` folder.

For full module configuration details and troubleshooting, read the [Documentation](https://inmsuvo.github.io/apk-fortify/docs).

## Requirements

- Android 7.0 (API 24) or higher (tested up to Android 15 / API 36)
- Sufficient free storage for temporary APK repacking and output signing

## Notice

Fortify is intended solely for personal code protection and legitimate security hardening of applications you own or are authorized to protect. Unauthorized modification or redistribution of third-party software is strictly prohibited.
