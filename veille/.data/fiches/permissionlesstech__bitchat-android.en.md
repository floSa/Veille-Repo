# permissionlesstech/bitchat-android

> **Peer-to-peer Android messaging over Bluetooth mesh and Nostr relays, with no account.**

## The problem
Classic messengers require an account, a number and a central server, and stop without Internet.

## What it actually does
Relays messages over Bluetooth LE across several hops (7 at most), or through Nostr relays on the Internet.
Encrypts private mesh messages with the Noise protocol, offers Tor and an emergency wipe.
Compatible at protocol level with the iOS version.

## How it is wired
```mermaid
flowchart TD
  UI["ChatScreen"] --> VM["ChatViewModel"]
  VM --> CP["CommandProcessor"]
  CP --> MR["MessageRouter"]
  MR --> BLE["BluetoothMeshService"]
  VM --> NC["NostrClient"]
  NC --> Tor["TorManager"]
  CP --> ES["EncryptionService"]
```

## Trying it
```bash
git clone https://github.com/permissionlesstech/bitchat-android.git
cd bitchat-android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Cost and gotchas
Building requires Android Studio and the SDK (API 26+). The app asks for Bluetooth, location and notifications.
GPL-3.0 licence.

## What it is not
Not a reusable library: it is a complete application.
The mesh's radio behaviour can only be tested on real devices.

## Alternatives
No alternative named in the README.

## For you
Skip for a data or MLOps profile: interesting as a study of an offline protocol, but no use in a pipeline.
