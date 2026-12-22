# dmunozv04/iSponsorBlockTV

> **A self-hosted service that skips YouTube sponsors** on TVs and consoles.

## The problem
The extensions that skip sponsors do not exist on TV apps.

## What it actually does
Connects to the YouTube TV app and skips known SponsorBlock segments; can mute ads.
Compatible with Apple TV, Android TV, consoles, Chromecast and Roku.
A text wizard produces the configuration; adding a device is done through local discovery or a TV code.

## How it is wired
```mermaid
flowchart TD
  main["src/main.py"] --> core["iSponsorBlockTV/main.py"]
  wiz["setup_wizard.py"] --> cfg["config_setup.py"]
  core --> cfg
  core --> ytl["ytlounge.py"]
  core --> dial["dial_client.py"]
  ytl --> api["api_helpers.py"]
```

## Trying it
No command in the README: it refers to the installation wiki.

## Cost and gotchas
Free, GPL-3.0; requires an always-on machine with access to youtube.com. Shorts are poorly supported.
Depends on YouTube interfaces that can change.

## What it is not
It is not a network ad blocker.
Muting does not work with AirPlay to another speaker.

## Alternatives
No alternative named in the README.

## For you
Skip it for work: home comfort, at most for your personal server.
