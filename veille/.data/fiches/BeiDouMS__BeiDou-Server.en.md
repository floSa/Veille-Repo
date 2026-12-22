# BeiDouMS/BeiDou-Server

> **MapleStory server emulator derived from Cosmic, localized in Chinese, with web administration.**

## The problem
Running a private server of the game in Chinese, with an administration interface, requires many adaptations.

## What it actually does
Java server that creates its database and runs the scripts according to the language.
Exposes a versioned API on port 8686, documented with Swagger.
A Vue interface (`gms-ui`) administers it; client and server are also provided in releases.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> SRC["gms-server/src"]
  SRC --> SC["gms-server/scripts"]
  SRC --> WZ["gms-server/wz"]
  UI["gms-ui/src"] -->|API 8686| SRC
  CF["gms-ui/config"] --> UI
```

## Trying it
```bash
npm install -g yarn
yarn install
yarn dev
```

## Cost and gotchas
Free. Requires OpenJDK 21, Maven and MySQL 8 at minimum, plus Node 20 for the interface. The interface's images come from maplestory.io.

## What it is not
It is not an official project of the game; the rights to the game are not addressed. The Docker configuration lives in another repository.

## Alternatives
- P0nk/Cosmic: the original project, not localized.

## For you
Skip, since it is a private game server with no data use and an uncertain legal footing.
