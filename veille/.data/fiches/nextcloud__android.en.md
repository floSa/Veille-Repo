# nextcloud/android

> **Nextcloud Android client** to access your files on your own server.

## The problem
Without a mobile client, the files of a Nextcloud server remain awkward to view and sync from a phone.

## What it actually does
Application available on Google Play, F-Droid and Obtainium. Judging from the architecture: a local Room database, background tasks for uploads and offline sync, media playback, document scanning and push notifications.

## How it is wired
Simplified diagram based on the chart.
```mermaid
flowchart TD
  ui["FileDisplayActivity"] --> vm["AssistantViewModel"]
  vm --> repo["ClientRepository"]
  repo --> db["NextcloudDatabase"]
  repo --> fact["ClientFactoryImpl"]
  fact --> srv["Serveur Nextcloud"]
  up["FileUploadWorker"] --> repo
```

## Trying it
```bash
adb logcat --pid=$(adb shell pidof -s 'com.nextcloud.client') > logcatOutput.txt
```
The only useful documented command: log collection; installation goes through the stores.

## Cost and gotchas
Free, but you need a Nextcloud server. No push notifications in the F-Droid builds.

## What it is not
Not the server: backend bugs are reported elsewhere. The README header announces AGPL-3.0 or GPL-2.0.

## Alternatives
None named in the README.

## For you
Skip it as code to study for data: it is only useful as an application if you already host Nextcloud.
