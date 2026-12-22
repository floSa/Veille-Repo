# fish2018/webhtv

> **Android video application** derived from FongMi/CatVod, with customisable web home pages.

## The problem
Applications of this kind offer a fixed home page that is hard to adapt.

## What it actually does
Turns the home screen into an HTML/JavaScript page calling native functions (search, playback, proxy). Adds remote management, synchronisation, site health and user scripts, with JS and Python engines.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> C["catvod/src"]
  C --> Q["quickjs/src"]
  C --> P["chaquo/src"]
  A --> N["third_party/mpv-player-jni"]
  A --> W["webhome-devkit"]
  A --> R["serveur relais distant"]
```

## Trying it
```bash
git clone https://github.com/fish2018/webhtv.git
cd webhtv
printf 'sdk.dir=%s\n' "$ANDROID_HOME" > local.properties
bash gradlew :app:assembleMobileArm64_v8aDebug
```

## Cost and gotchas
Heavy build chain (JDK 21, Android SDK 37, Python 3.10). You provide the content sources yourself, with copyright risks.

## What it is not
Includes no video, channel or source. Presented for study, with no commercial service.

## Alternatives
FongMi (TV): the upstream base.

## For you
Ignore it: a living-room media player, unrelated to data or MLOps.
