# krishnassh/gophertube

> Terminal YouTube client to search and play videos with mpv and yt-dlp.

## The problem
Watching YouTube in a browser weighs heavily on a modest machine.

## What it actually does
`main.go` reads a TOML config and shows fzf menus. Search scrapes YouTube without an API key, playback goes through mpv, downloads through yt-dlp, with thumbnail preview via chafa. Playlist search, selectable quality, downloads menu, 8 themes.

## How it is wired
```mermaid
flowchart TD
  A["main.go"] --> B["internal/cli/app.go"]
  B --> C["internal/cli/fzf.go"]
  C --> D["internal/cli/player.go"]
  C --> E["internal/cli/downloads.go"]
  B --> F["internal/services/ytscrape.go"]
  F --> G["internal/services/playlist.go"]
```

## Trying it
```bash
curl -sSL https://raw.githubusercontent.com/KrishnaSSH/GopherTube/main/install.sh | bash
gophertube
```

## Cost and gotchas
Free, no API key. You need to install fzf, chafa, mpv and yt-dlp (ffmpeg optional). Go 1.26+ only to compile. The README also promotes a "GTUBE" cryptocurrency on pump.fun.

## What it is not
Not an official tool: it scrapes the site, so it breaks as soon as YouTube changes its page. The binary AUR package is not maintained by the author.

## Alternatives
No alternative named in the README (it relies on yt-dlp and mpv).

## For you
Ignore: a hobby player, dependent on fragile scraping and unrelated to data or MLOps.
