# everypolitician/everypolitician-data

> **Open data** on the legislators of many countries, for developers and analysts.

## The problem
Lists of elected officials are scattered, in different formats, with identifiers that do not match.

## What it actually does
Stores one folder per legislature in `data/`.
Rake tasks fetch the sources, reconcile identifiers and produce Popolo and CSV.
`countries.json` serves as the entry point for programs.
The project is paused.

## How it is wired
```mermaid
flowchart TD
  A["rake_build/fetch_sources.rb"] --> B["lib/source/"]
  B --> C["lib/reconciliation/"]
  C --> D["generate_ep_popolo.rb"]
  D --> E["data/"]
  D --> F["generate_final_csvs.rb"]
  E --> G["countries.json"]
```

## Trying it
```bash
bundle exec rake clean default
REBUILD_SOURCE=official bundle exec rake clean default
```

## Cost and gotchas
You need Ruby and, for Morph sources, a morph.io key in `MORPH_API_KEY`.
The README cites the RawGit CDN, and no license is declared.

## What it is not
It is not an up-to-date database: the project is announced as paused and the last push dates from 2023.
Data pull requests are refused.

## Alternatives
None named in the README.

## For you
Skip it for a current analysis, since the data is frozen and has no stated license; useful only as an example of identifier reconciliation.
