# samolego/Canta

> **Uninstaller for preinstalled Android apps**, without root, via Shizuku.

## The problem
Apps imposed by the manufacturer cannot be uninstalled from the settings.

## What it actually does
Uninstalls system or user apps by going through Shizuku.
Offers recommendations drawn from the Universal Debloat List.
Recovers apps already removed.
Web version usable over USB from a Chromium browser.

## How it is wired
```mermaid
flowchart TD
  AND["androidApp/src"] --> UI["composeApp/src"]
  WEB["webApp/src"] --> UI
  UI --> PKG["packages/src"]
  PKG --> STUB["hiddenApiStubs"]
  PKG --> HLP["helper/src"]
```

## Trying it
No command documented: install and enable Shizuku, then Canta, and tap the trash icon.

## Cost and gotchas
Free (LGPL-3.0). Android 9 minimum. Removing a critical app can cause a boot loop and force a factory reset.

## What it is not
No guarantee against data loss: use at your own risk.
Some apps on Oplus devices resist.

## Alternatives
None named in the README.

## For you
Skip: personal phone cleanup, unrelated to your job.
