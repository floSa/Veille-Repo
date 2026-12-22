# matan-h/Transfer

> A local **file server** on Android, accessible by browser or curl over Wi-Fi.

## The problem
Moving a file between devices without a USB stick, Samba or the cloud is surprisingly painful.

## What it actually does
The application serves a chosen folder over HTTP on the local network, with upload and download. A dialog allows or denies each new device; optional password; pasting the clipboard into a text file.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LIB["libs.versions.toml"] --> AB
  KEY["transfer-key.jks.gpg"] --> AB
  AB --> SRC["app/src - serveur HTTP et UI"]
  FAST["fastlane/metadata"] --> SRC
```

## Trying it
```bash
curl -T yourfile.txt <ip>:8000
curl <ip>:8000/yourfile.txt
```
The address is shown in the application after "Start Server".

## Cost and gotchas
Free. Traffic is unencrypted HTTP: restrict it to trusted networks and keep the per-device confirmation.

## What it is not
It is not a cloud service nor a sync, and it only works within the same network. The port cannot be configured yet.

## Alternatives
None named as a repository; the README mentions `uploadserver` in Termux.

## For you
Worth watching as a troubleshooting tool for sending a file from a phone with curl; no impact on your pipelines.
