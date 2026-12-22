# ihhub/fheroes2

> **Free recreation of the Heroes of Might and Magic II engine**, for players.

## The problem
The original game is ageing: dated resolution, interface and artificial intelligence.

## What it actually does
Engine written from scratch, cross-platform, with high resolution, improved AI and fixes.
Uses the resources of the original game or of its demo.
Translations, maps and documentation site are maintained in the repository.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> GM["src/fheroes2/"]
  GM --> EN["src/engine/"]
  EN --> TP["src/thirdparty/"]
  GM --> DATA["files/data/"]
  GM --> MAP["maps/"]
  AND["android/app/"] --> CM
```

## Trying it
No command in the README; it points to the installation guide.

## Cost and gotchas
Free, but the game resources (owned by Ubisoft) must be bought on GOG or Ubisoft Store, otherwise use the demo.

## What it is not
Not the complete game nor an AI training platform: no interface of that kind is documented.

## Alternatives
None named in the README.

## For you
Skip professionally: it is a hobby; the game AI's C++ code remains a possible read, nothing more.
