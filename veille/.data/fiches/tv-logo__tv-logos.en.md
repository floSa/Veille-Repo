# tv-logo/tv-logos

> **Television channel logos by country, for dark backgrounds, in PNG format.**

## The problem
Programme guides and IPTV players need consistent, legible logos.
Gathering them channel by channel takes a long time.

## What it actually does
512 px wide PNG logos sorted by country and theme in `countries` and `misc`.
Regular lowercase naming with a country code.
A PHP script generates a mosaic per folder.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> FR["countries/france"]
  RD --> US["countries/united-states"]
  RD --> MISC["misc/vod"]
  GEN["generate-all-logos-mosaics.php"] --> MO["mosaïques markdown"]
  FR --> MO
```

## Trying it
No command: copy the raw URL of a logo, for example `discovery-channel-us.png`.

## Cost and gotchas
Free for personal use according to the author, resale forbidden.
The logos are trademarks; the README mentions CC BY-SA and BY-NC-SA licences, and no licence is declared.

## What it is not
Not a dataset freely reusable commercially.
Direct links are not guaranteed.

## Alternatives
None named in the README.

## For you
Skip: the rights are too unclear to train or publish anything with these images.
