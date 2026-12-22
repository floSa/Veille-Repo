# f/textream

> **Free teleprompter for Mac, iPhone and iPad** that follows your voice, for speakers and streamers.

## The problem
Reading a script while looking at the camera is hard with an ordinary document.

## What it actually does
Three modes: word-by-word tracking, constant scrolling, voice-activated scrolling.
Display as an overlay, floating window or full screen.
Remote control through a browser and a director mode via WebSocket.
The iOS app records video without burning in the text.

## How it is wired
```mermaid
flowchart TD
  ED["ContentView.swift"] --> SVC["TextreamService.swift"]
  SVC --> OV["NotchOverlayController.swift"]
  OV --> SP["SpeechRecognizer.swift"]
  SVC --> BR["BrowserServer.swift"]
  SVC --> DIR["DirectorServer.swift"]
```

## Trying it
```bash
brew install textream
git clone https://github.com/f/textream.git
```

## Cost and gotchas
macOS 15 minimum. Speech recognition may send audio to Apple.
Remote traffic is not encrypted: trusted local network only.

## What it is not
Not available on Windows or Linux.
The Director version handles only one page of text.

## Alternatives
No alternative named in the README.

## For you
Watch: handy for recording demos or tutorials if you have a Mac, with no direct link to data.
