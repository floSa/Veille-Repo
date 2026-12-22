# jokecamp/FootballData

> **Collection of football data** in CSV and JSON, for analysts and the curious.

## The problem
Results and squads are scattered across many sites and formats. Assembling a training set takes cleaning.

## What it actually does
Each folder contains a set per league or competition: Premier League 1992 to 2015, Bundesliga, MLS, World Cups, European championships, football-data.co.uk files with odds, geolocated stadiums. A few conversion scripts accompany it all.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> EPL["EPL 1992 - 2015"]
  RD --> FD["football-data.co.uk"]
  RD --> WC["World Cups"]
  RD --> MLS["MLS"]
  PR["Parsers"] --> EPL
  FD --> ALL["Football-results 22 countries"]
```

## Trying it
No documented command: clone or download the files.

## Cost and gotchas
Free. The sources have their own terms (some data under Creative Commons) and the README warns that files and schemas move: fork to freeze them.

## What it is not
It is not an up-to-date feed nor an API: the data is old, coverage uneven (World Cups very partial) and the cited ESPN API has been withdrawn.

## Alternatives
None hosted by the repository replaces it; the README refers to openfootball and football-data.co.uk.

## For you
Skip for a serious project: frozen and heterogeneous data; acceptable only for a teaching exercise in cleaning.
