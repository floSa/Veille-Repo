# plenaryapp/awesome-rss-feeds

> **Directory of RSS feeds in OPML, sorted by country and by topic.**

## The problem
Finding reliable feeds to start an aggregator takes a long time.
A new reader stays empty.

## What it actually does
About 500 recommended feeds by topic and more than 250 news sources by country.
Each list exists as OPML with and without categories.
It feeds the Plenary Android app.

## How it is wired
```mermaid
flowchart TD
  rd["README.md"] --> rec["recommended/with_category"]
  rd --> cou["countries/with_category"]
  fx["awesome-rss-fixup.sh"] --> rec
  fx --> cou
  rec --> rwo["recommended/without_category"]
  cou --> cwo["countries/without_category"]
```

## Trying it
No documented command: import an OPML file into an RSS reader.

## Cost and gotchas
Free, CC0 license.
The validity of the addresses is not guaranteed; some are HTTP or point to old services.

## What it is not
It is neither an aggregator nor an API.
It is not an article dataset: only feed addresses.

## Alternatives
No alternative named in the README.

## For you
Watch it: a free starting point for a news corpus or an automated monitoring feed, provided you test the feeds first.
