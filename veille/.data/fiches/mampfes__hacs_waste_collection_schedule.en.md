# mampfes/hacs_waste_collection_schedule

> A Home Assistant component that retrieves waste collection calendars.

## The problem
Collection dates are published on different sites, not integrated with home automation.

## What it actually does
Queries providers every day, reads ICS files or generates recurring dates.
Feeds the Home Assistant calendar.
Configurable through the UI or in YAML. A 3.0 pre-release rewrites the sources.

## How it is wired
```mermaid
flowchart TD
  H["hacs.json"] --> CC["custom_components"]
  TR["default_translations.py"] --> CC
  CC --> DS["doc/source"]
  CC --> DI["doc/ics"]
  UP["update_docu_links.py"] --> RD["README.md"]
  TS["tests"] --> CC
```

## Trying it
No command: install via HACS or copy `waste_collection_schedule` into `config/custom_components/`.

## Cost and gotchas
Home Assistant required. A source may break if the site changes. 3.0 changes some labels.

## What it is not
Not a standalone service: a Home Assistant component.

## Alternatives
None named in the README.

## For you
Skip it: home automation, unrelated to your job.
