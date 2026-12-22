# hanxinhao000/ZeroTermux

> Termux fork with backup and container switching, for Android beginners.

## The problem
Termux requires manual settings to back up, change package sources or install a distribution.

## What it actually does
It adds backup and restore, container and source switching, and installation of Linux distributions.
The default sources are Chinese mirrors.
The README advises moving on to official Termux afterwards.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle"] --> app["app/src"]
  libs["app/libs"] --> app
  app --> shared["termux-shared"]
  app --> view["terminal-view"]
  view --> emu["terminal-emulator"]
```

## Trying it
No documented command: download the prebuilt APK at the address given in the README.

## Cost and gotchas
Free; the APK comes from a third-party server and the restore packages from the Internet, at the user's own risk.

## What it is not
Not the official Termux, which the README recommends to users outside China.
Commercial use is forbidden according to the README, despite the announced GPL.

## Alternatives
- termux/termux-app: the original project, which the README recommends.

## For you
Ignore: prefer official Termux, the provenance of the binaries is hard to check here.
