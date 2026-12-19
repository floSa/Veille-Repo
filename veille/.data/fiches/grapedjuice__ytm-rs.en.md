# grapedjuice/ytm-rs

> Native desktop client for YouTube Music, written in Rust, with no embedded browser (Aeri).

## The problem
Most desktop YouTube Music apps are the website in a hidden browser, hungry for memory and disk space.

## What it actually does
Native interface that plays the YouTube Music stream: library, queue, equalizer, word-by-word karaoke lyrics, 30 themes, downloads as `.m4a` or `.opus`, shared listening for up to 16 people, transfer from Spotify, Last.fm and ListenBrainz scrobbling. The README claims about 130 MB of memory during playback versus 496 MB for Chrome.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  UI["Interface native Rust"] --> YT["YouTube Music"]
  UI --> LY["Fournisseurs de paroles"]
  UI --> JAM["Relais Cloudflare Worker (server/)"]
  UI --> SC["Last.fm, ListenBrainz, Discord"]
```

## Trying it
```bash
git clone https://github.com/grapedjuice/ytm-rs.git
cd ytm-rs
cargo build --release
```

## Cost and gotchas
Free. Unofficial client: changes to YouTube Music may break playback, login or lyrics. The macOS app is not notarized. Building requires the Rust toolchain.

## What it is not
Not a general-purpose offline player: it depends on the YouTube Music service. The shared-listening relay is hosted by the author.

## Alternatives
Pear Desktop: compared in the README, heavier (638 MB during playback) because it embeds a browser.

## For you
Ignore for a data, AI or MLOps profile: a consumer music player, unrelated to your work.
