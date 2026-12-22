# tomakino/lyricon

> **Xposed module that displays music lyrics in the Android status bar.**

## The problem
Following lyrics forces you to keep the player open on screen. The status bar does not display any natively.

## What it actually does
Injects itself into System UI and displays lyrics word by word, with translation and duet mode.
Separate plugins supply lyrics depending on the player.
Font, position, logo and animations are adjustable.

## How it is wired
```mermaid
flowchart TD
  XP["xposed/src - hook System UI"] --> SBL["lyric/statusbarlyric"]
  SBL --> VW["lyric/view"]
  VW --> ST["lyric/style"]
  BR["lyric/bridge - plugins"] --> VW
  UI["ui/src - réglages"] --> BR
  UI --> CM["common/src"]
```

## Trying it
No command documented: install the APK, enable the module in LSPosed on System UI, reboot, then add a plugin.

## Cost and gotchas
Free, but it requires Android 9 or later, root access and LSPosed. Modifying System UI can destabilize the phone.

## What it is not
It is not a music player, and it does not work without root. Support for a player depends on a plugin or a native integration.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is a rooted Android customization unrelated to your job.
