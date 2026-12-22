# jonashcroft/Nowify

> **Vue page displaying the current Spotify track, for a Raspberry Pi screen.**

## The problem
Displaying the song being played on a dedicated screen requires Spotify authentication.

## What it actually does
Queries the Spotify Web API with access and refresh tokens.
Shows artist, cover art and a matching background color.
Deploys on a static host such as Netlify.

## How it is wired
```mermaid
flowchart TD
  mn["src/main.js"] --> ap["src/App.vue"]
  ap --> au["Authorise.vue"]
  ap --> np["NowPlaying.vue"]
  env[".env.sample"] --> au
  np --> ut["utils.js"]
```

## Trying it
No command documented: fork, link to Netlify and fill in the Spotify keys.

## Cost and gotchas
GitHub, Netlify and Spotify accounts required; the project targets Node 14, now obsolete.
The redirect URI must match exactly.

## What it is not
Not a music player.
The author presents it as a learning exercise.

## Alternatives
No alternative repository named in the README.

## For you
Skip: an aging display gadget, with nothing for data or AI.
