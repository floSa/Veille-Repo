# spin311/epic-free-games-claim

> **Browser extension** that claims free games from stores, for gamers.

## The problem
Free offers expire if you forget to claim them.

## What it actually does
Checks Epic, Steam, GOG, IndieGala and Prime Gaming on a schedule.
Clicks the claim buttons using the sessions already open.
Keeps settings and codes in the browser; 17 languages.

## How it is wired
```mermaid
flowchart TD
  BG["background.ts"] --> SC["scheduling.ts"]
  BG --> CS["epic et steam content.ts"]
  CS --> EG["epicGames.ts"]
  EG --> CH["claimHistory.ts"]
  APP["popup/App.tsx"] --> HK["hooks useStorage"]
  HK --> BG
```

## Trying it
```bash
git clone https://github.com/spin311/epic-free-games-claim.git
cd epic-free-games-claim/wxt-dev-wxt
npm install
npm run build
```

## Cost and gotchas
Node 20 to build. Only claims if the browser is running; Prime Gaming requires Amazon Prime. Uninstalling opens a feedback page with version and browser.

## What it is not
Not a server tool: Epic blocks headless browsers.
The stores can change their pages at any time.

## Alternatives
vogler/free-games-claimer: command line, Node or Docker, made for a server.

## For you
Skip: a gamer's convenience, of no professional interest.
