# straight-tamago/misaka

> **iOS app** for customisation without jailbreak, distributed as an IPA to iPhone owners.

## The problem
iOS severely limits interface customisation without a jailbreak.

## What it actually does
Offers more than 24 tweak repositories by default and more than 400 modifications, according to the README.
Installs via AltStore, Sideloadly or TrollStore.
According to the code, this repository only contains the showcase website, not the app's code.

## How it is wired
The diagram only covers the website.
```mermaid
flowchart TD
  R1["index.html"] --> S1["Misaka/index.html"]
  S1 --> S2["Misaka/js/main.js"]
  S1 --> S3["Misaka/js/smooth-scroll.js"]
  S1 --> C1["Misaka/css/style.css"]
  C1 --> C2["Misaka/css/bootstrap.min.css"]
```

## Trying it
No documented command. Download the IPA from the link in the README.

## Cost and gotchas
Free, but requires a tool for installing outside the App Store.
The binary cannot be audited from this repository, and the tweaks come from third parties.

## What it is not
It is not open source code of the app, despite the repository's MIT license.
The last push dates from September 2024.

## Alternatives
None named in the README as a replacement.

## For you
Skip, since the binary is opaque and the subject has no link with data or AI.
