# rwv/chinese-dos-games

> **Catalogue of Chinese DOS games with a download script**, for retrogaming enthusiasts.

## The problem
Old Chinese-language DOS games are scattered and hard to find.

## What it actually does
`games.json` describes the games and `download_data.py` downloads their files.
The site that runs them in an emulator lives in another repository.
The list can be browsed at dos.lol.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> DL["download_data.py"]
  DL --> GAMES["games.json"]
  CON["CONTRIBUTING.md"] --> GAMES
  GAMES --> DATA["Fichiers de jeux"]
```

## Trying it
```bash
python download_data.py
```

## Cost and gotchas
Python 3. The author openly acknowledges that the content infringes copyright.
The repository's GPL-3.0 grants no rights over the games.

## What it is not
It is not an emulator.
It is not a legally reusable dataset.

## Alternatives
- rwv/chinese-dos-games-web: the site's code, if you want to play in the browser.

## For you
Skip: legally fragile content with no data use.
