# sam1am/anyapk

> **Android installer** going through local wireless ADB, for owners who install their own APKs.

## The problem
The developer verification imposed by Google complicates installing apps outside approved channels. Going through ADB usually requires a computer.

## What it actually does
The app pairs with the phone's own wireless debugging, with a six-digit code entered from a notification.
It then installs `.apk`, `.apks`, `.apkm` and `.xapk` files, `.obb` files included, in one session.
It offers itself as an APK handler from any file explorer and can update itself from the GitHub releases. No root is required.

## How it is wired
```mermaid
flowchart TD
  U["Propriétaire de l'appareil"] --> M["MainActivity.kt"]
  U --> I["InstallActivity.kt"]
  M --> P["PairingInputService.kt"]
  P --> D["AdbMdns.kt"]
  P --> A["AdbInstaller.kt"]
  I --> B["PackageBundle.kt"]
  I --> A
  M --> C["UpdateChecker.kt"]
```

## Trying it
```bash
adb install anyapk-<version>-arm64-v8a.apk
```
You can also directly open the APK downloaded from the releases.

## Cost and gotchas
Android 11 minimum. Developer options and wireless debugging must be enabled, and the latter turns off at each reboot.
No declared license: reusing the code is not permitted by default.

## What it is not
Not an app store or an antivirus: nothing checks the origin of the installed APKs.
Leaving debugging enabled widens the phone's attack surface.

## Alternatives
No other repository is offered in the README as an alternative.

## For you
Skip: a personal Android convenience, of no use in data or MLOps, and with no license to reuse its code.
