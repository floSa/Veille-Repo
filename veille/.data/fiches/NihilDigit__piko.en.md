# NihilDigit/piko

> Unofficial **cross-platform client** for the PikPak online storage service.

## The problem
Browsing and sorting large volumes of files on this cloud is awkward with existing tools.

## What it actually does
Tabbed and gallery browsing, parsing of magnet links and shares, archive browsing without extraction, video trimming, batch renaming, duplicate finding and multi-connection transfers. Builds carry a SLSA level 3 attestation.

## How it is wired
```mermaid
flowchart TD
  A["app/src Android"] --> B["ui/src"]
  C["desktopApp/src"] --> B
  B --> D["ui-drive/src"]
  B --> E["ui-player/src"]
  D --> F["ui-core/src"]
  F --> G["shared/src"]
  H["cli/src"] --> G
```

## Trying it
No documented command: packages are in the releases.

## Cost and gotchas
A PikPak account is mandatory, and its paid plans are not detailed here. macOS, Linux and iOS are experimental; the IPA is not signed.

## What it is not
Not a storage service, nor the official client. Very recent repository (September 2026), interfaces likely to change.

## Alternatives
No comparison: 52funny/pikpakcli is cited as a source of inspiration.

## For you
Skip: tied to a single consumer cloud provider, with no data use.
