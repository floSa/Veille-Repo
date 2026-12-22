# CeuiLiSA/Pixiv-Shaft

> **Unofficial Android client for Pixiv: illustrations, manga, novels, FANBOX and pixiv COMIC.**

## The problem
Mobile access to Pixiv limits filters, downloads and sorting by popularity without a subscription.

## What it actually does
Recommendations, rankings, filtered search, manga and novel readers, batch download with resume and sending to aria2. AI features upscale images, cut out subjects, translate manga (an OpenAI-compatible endpoint is possible) and interpolate animations.

## How it is wired
```mermaid
flowchart TD
  app["app/src"] --> feeds["feeds"]
  feeds --> models["models"]
  app --> aq["actionqueue"]
  aq --> pm["progressmanager"]
  app --> ws["websocket"]
  ws --> comm["communication"]
```

## Trying it
```bash
git clone https://github.com/CeuiLiSA/Pixiv-Shaft.git
cd Pixiv-Shaft
./gradlew assembleDebug
```

## Cost and gotchas
Free, with a Pro or Max subscription to raise the popularity-sorting quota. Pixiv account. Building: JDK 17 and Android SDK 36. GPL-2.0.

## What it is not
Not an official app. The works remain protected by copyright; the project says it is for learning purposes.

## Alternatives
No alternative named in the README.

## For you
Skip it: a leisure Android app, with nothing to add to data or MLOps work.
