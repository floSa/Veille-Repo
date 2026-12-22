# kavishdevar/librepods

> **Application** that makes AirPods features available on Android and Linux.

## The problem
Outside Apple devices, AirPods lose noise control, accurate battery level and ear detection.

## What it actually does
Implements the proprietary protocol: listening modes, ear detection, battery, renaming, head gestures.
Android client in Kotlin with a native hook, Linux client in Qt and a rewrite in Rust.
Some features require spoofing Apple's vendor ID.

## How it is wired
```mermaid
flowchart TD
  M["MainActivity.kt"] --> S["AirPodsService.kt"]
  S --> B["AACPManager.kt"]
  B --> H["l2c_fcr_hook.cpp"]
  L["linux/main.cpp"] --> Q["Main.qml"]
  L --> BM["BluetoothMonitor.cpp"]
```

## Trying it
```bash
DeviceID = bluetooth:004C:0000:0000
```
Line to add to `/etc/bluetooth/main.conf` for the spoofing, at the user's own risk. Installation is deferred to Android and Linux links.

## Cost and gotchas
Free, GPL-3.0. On Android, some features go through root and Xposed.
A third-party site poses as the official site.

## What it is not
Not an Apple product nor endorsed by Apple.
No Find My or spatial audio; parts of the code are AI-generated.

## Alternatives
- CAPod: companion app for non-rooted Android.
- MagicPods: equivalent for Windows.

## For you
A personal comfort if you wear AirPods on Linux; nothing for your data work.
