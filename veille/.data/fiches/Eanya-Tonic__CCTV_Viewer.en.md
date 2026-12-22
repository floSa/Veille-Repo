# Eanya-Tonic/CCTV_Viewer

> **Android TV app** showing online Chinese channels with a remote control.

## The problem
The channels' websites are not usable with a remote on a TV box.

## What it actually does
Loads the web pages of CCTV and provincial channels in a WebView.
Channel switching with arrows or digits, programme info displayed.
Tencent's X5 engine optional for old devices.

## How it is wired
```mermaid
flowchart TD
  ld["LoadingActivity"] --> ma["MainActivity"]
  ma --> epg["EpgRepository"]
  ma --> x5["X5Kernel"]
  ma --> se["SettingsActivity"]
  se --> dl["DownloadActivity"]
  dl --> x5
```

## Trying it
```bash
# Aucune commande documentée : télécharger l'APK depuis Releases.
```

## Cost and gotchas
Free (MIT). The X5 engine brings in Tencent's privacy policy and may cause reboot loops.
Depends on third-party web pages that may change.

## What it is not
Not a stream provider: it displays existing sites.
Aimed at a Chinese-speaking audience.

## Alternatives
No alternative named in the README.

## For you
Skip: a Chinese television player, unrelated to your job.
