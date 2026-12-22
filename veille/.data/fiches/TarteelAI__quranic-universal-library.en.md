# TarteelAI/quranic-universal-library

> Content management system for Quranic data, aimed at editors and reusers.

## The problem
Quranic translations, exegeses, audio and page layouts come from scattered sources that are hard to correct and version.

## What it actually does
A Ruby on Rails application with an Active Admin back office: management of translations, tafsirs, audio and segments, Arabic scripts, mushaf layouts, grammar and morphology. It versions content, manages roles, imports and exports. Two Postgres databases separate Quranic content from CMS data.

## How it is wired
```mermaid
flowchart TD
  ADM["app/admin"] --> MOD["app/models"]
  CTRL["app/controllers"] --> MOD
  MOD --> DB["db/migrate et schema.rb"]
  IMP["lib/importer"] --> MOD
  MOD --> EXP["lib/exporter"]
  TASKS["lib/tasks"] --> EXP
  DOCK["docker-compose.yml"] --> NGX["docker/ nginx"]
```

## Trying it
No command documented in the README; it points to the online documentation.

## Cost and gotchas
Code under MIT. You need Ruby, two Postgres databases and to load a dump of the Quranic content. The rights on the distributed resources must be checked separately.

## What it is not
It is not a reading app for the general public, nor an API ready to consume: it is the editing tool. The data is obtained through the site's downloads.

## Alternatives
None named in the README.

## For you
Only of interest for an aligned Arabic audio-text corpus, to be taken from the site's datasets; skip the Rails application itself.
