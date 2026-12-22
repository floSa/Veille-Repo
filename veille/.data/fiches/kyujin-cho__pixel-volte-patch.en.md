# kyujin-cho/pixel-volte-patch

> **Android app** that enables VoLTE on Tensor Pixels, mainly on LG U+ in Korea.

## The problem
LG U+ does not provision the VoLTE configuration on imported Pixels, which do support it.
Without it, IMS stays disabled on the device.

## What it actually does
Forces the carrier configuration through the internal `overrideConfig()` API, without root or a modified bootloader.
Goes through Shizuku, started over ADB, to reach system APIs.
`Moder` and `OverrideSet` prepare the values, a privileged service applies them.
A diagnostics module produces crash reports with masked identifiers.

## How it is wired
```mermaid
flowchart TD
  home["HomeActivity.kt"] --> pages["pages/"]
  pages --> moder["Moder.kt"]
  moder --> ovr["OverrideSet.kt"]
  moder --> psc["PrivilegedServiceClient.kt"]
  psc --> aidl["IPrivilegedService.aidl"]
  aidl --> ps["PrivilegedService.kt"]
  ps --> brk["BrokerRunner.kt"]
```

## Trying it
```bash
adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
```

## Cost and gotchas
Tensor Pixel on Android 11 or later, a computer with Android Platform Tools and the Shizuku app.
Since Android 16 QPR2 Beta 3, the setting can disappear on reboot; it must be redone after each system update.

## What it is not
Not a universal unlock: the README limits support to LG U+ and its virtual operators.
Other carriers are only reported by the community, untested by the author.

## Alternatives
No alternative named in the README.

## For you
Skip it, unless you have a Tensor Pixel on LG U+: the need is very local and outside data.
