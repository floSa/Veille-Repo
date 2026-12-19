# Yigder/Prism

> Independent Android music player on YouTube Music, with word-by-word lyrics, karaoke and local recommendations.

## The problem
Online music clients lock history, lyrics and recommendations onto their own servers.

## What it actually does
Unofficial YouTube Music client: synchronized lyrics from several sources, singing mode with vocal separation (Spleeter model via sherpa-onnx), mixes and statistics computed on the phone, offline downloads, Android Auto, TV, Chromecast. A Windows preview pairs by QR code.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Prism Android] --> B[YouTube Music]
  A --> C[Services de paroles]
  A --> D[Spleeter ONNX local]
  A --> E[Historique sur le téléphone]
  A <-->|Wi-Fi| F[Prism Windows]
```

## Trying it
The README gives no command: download `Prism.apk` on the phone (Android 8.0+) then install it, allowing unknown sources.

## Cost and gotchas
Free, with no Prism server and no tracking. Some features send text or an audio fingerprint to Google Translate or Shazam. Android Auto hides apps from outside the Play Store (developer mode required). Translations for the 31 languages are AI-made. 190 open issues.

## What it is not
Not affiliated with Google or YouTube. Not available on the Play Store. The Windows version remains an unsigned preview.

## Alternatives
No alternative named in the README.

## For you
Ignore: a consumer music app, unrelated to data, AI or MLOps, apart from its use of embedded ONNX models.
