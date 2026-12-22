# Saffsanity/sill

> **Displays a window** from your Mac on an iPhone or iPad, with finger or Pencil input.

## The problem
Using an app from your Mac on a phone often goes through an account and a third-party server.

## What it actually does
Captures a window with ScreenCaptureKit, encodes it in HEVC and sends it over TLS 1.3 to the device.
Sends back keystrokes, clicks and scrolls, with text clipboard and audio in beta.
Works over local network, USB, direct Wi-Fi or VPN, without an account.
Pairing by one-time code.

## How it is wired
```mermaid
flowchart TD
  MB["SillMenuBar"] --> HOST["SillHost capture et encodage"]
  HOST --> PROTO["StreamProtocol"]
  PROTO --> IOS["iOSClient"]
  IOS -->|"saisie"| PROTO
  TESTS["Tests/checks"] --> HOST
  SC["Scripts"] --> HOST
```

## Trying it
```bash
brew install --cask saffsanity/sill/sill
Scripts/make-app.sh --install --open
```

## Cost and gotchas
macOS 14 or later, iOS 17 or later. Requests screen recording and accessibility. The virtual screen relies on a private macOS API. `swift run SillHost` without `--pairing` has neither pairing nor encryption.

## What it is not
It is not a multi-window remote desktop: one window or the desktop at a time. The Mac must stay on and open.

## Alternatives
No alternative named in the README.

## For you
Skip for data work: a personal Apple comfort, possibly useful for following a training run from the sofa.
