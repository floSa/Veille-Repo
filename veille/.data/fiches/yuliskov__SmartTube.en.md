# yuliskov/SmartTube

> **Open-source video client** for Android TVs, ad-free and with SponsorBlock.

## The problem
The official TV app shows ads and offers few settings.

## What it actually does
Browsing and playback optimized for the remote, up to 8K and HDR depending on hardware.
SponsorBlock segment skipping, adjustable speed, live chat, picture-in-picture.
Built-in updater.

## How it is wired
```mermaid
flowchart TD
  M["MotherActivity.java"] --> V["ViewManager.java"]
  V --> B["BrowsePresenter.java"]
  B --> P["PlaybackPresenter.java"]
  P --> PM["PlayerManager.java"]
  PM --> E["ExoPlayerController.java"]
  P --> S["SponsorBlockController.java"]
```

## Trying it
```bash
git clone https://github.com/yuliskov/SmartTube.git
git submodule update --init
gradlew clean installStstableDebug
```

## Cost and gotchas
The README reports an infected development machine, possibly affected releases and exposed keys: check the version. Build with OpenJDK 14 or earlier.

## What it is not
Not for phones or non-Android TVs. Unofficial client: YouTube may block it.

## Alternatives
For phones, the README cites LibreTube, NewPipe and ReVanced.

## For you
Skip: living-room use, of no professional interest.
