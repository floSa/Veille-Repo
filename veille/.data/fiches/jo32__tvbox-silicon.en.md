# jo32/tvbox-silicon

> **Native player for TVBox subscriptions on Apple TV, iPhone, iPad and Mac.**

## The problem
TVBox subscriptions are designed for Android. On Apple devices, there is no native player that searches all sources at once.

## What it actually does
Imports TVBox JSON subscriptions and M3U or TXT lists, and merges the sources.
Searches all sources, manages favorites, offline download and AVPlayer playback.
Runs JSON, JavaScript, JAR and Python plugins on the device, and reads Quark, UC or AList drives.

## How it is wired
```mermaid
flowchart TD
  app["App - vues SwiftUI"] --> tv["Sources/TVCore - catalogues"]
  app --> med["Sources/TVMedia - vidéo"]
  tv --> jv["Runtime/JavaHost"]
  tv --> py["Runtime/PythonHost et NodeHost"]
  tv --> sv["Services/tmdb-match"]
  ts["Tests/TVCoreTests"] --> tv
```

## Trying it
```bash
export JAVA_HOME="$(/usr/libexec/java_home -v 19)"
Scripts/build-java-host.sh
Scripts/build-script-host.sh
Scripts/build-python-host.sh
xcodegen generate
open TVBox.xcodeproj
```

## Cost and gotchas
The Mac version is a free download, iPhone and Apple TV via TestFlight beta or sideload, a Pro offer exists. Compiling requires Xcode, XcodeGen, JDK 19, Maven and uv. Anonymous error reports are sent, can be disabled.

## What it is not
It is not a content service: the player hosts nothing and only shows the sources you add. Responsibility for the rights to these sources lies with the user.

## Alternatives
No alternative named in the README.

## For you
Skip, because it is a consumer media player with no use for data or AI.
