# Yubico/yubioath-flutter

> **Official application** for managing YubiKeys and their one-time codes.

## The problem
Storing 2FA secrets on the phone exposes the accounts; the hardware key needs an interface.

## What it actually does
It displays the key's information and manages the OATH codes stored on it.
It configures PIN, fingerprints, FIDO passkeys, PIV certificates and OTP slots, and allows a reset.
On desktop it goes through a Rust helper, on Android through native code.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app/"]
  app --> fido["lib/fido/"]
  app --> wid["lib/widgets/"]
  app --> andr["lib/android/"]
  app --> help["helper/src Rust"]
  help --> desk["windows/ linux/ macos/"]
```

## Trying it
No documented command: download from Yubico's website.

## Cost and gotchas
Free application but a YubiKey to buy. Linux requires `pcscd` and HID permissions.
The `_YA_TRAY_CLIPBOARD` variable receives the codes: only put a trusted binary there.

## What it is not
It is not a standalone 2FA application: without a key, it is useless.
The iOS version is a separate repository.

## Alternatives
- Yubico/yubikey-manager: for the command line.

## For you
Unrelated to data; install it only if you own a YubiKey to protect your access.
