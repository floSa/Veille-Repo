# openspout/openspout

> PHP library for reading and writing CSV, XLSX and ODS spreadsheets as streams, with low memory.

## The problem
Loading a large XLSX into memory with a classic library blows up PHP's RAM.

## What it actually does
Community fork of `box/spout`. Streaming read and write of CSV, XLSX and ODS, with under 3 MB of memory claimed. Readers produce Row objects made of Cells, which writers serialise with per-format style and sheet managers.

## How it is wired
```mermaid
flowchart TD
  A["src/Reader/XLSX/Reader.php"] --> B["src/Common/Entity/Row.php"]
  C["src/Reader/CSV/Reader.php"] --> B
  B --> D["src/Common/Entity/Cell.php"]
  B --> E["src/Common/Entity/Style/Style.php"]
  B --> F["src/Writer/XLSX/Writer.php"]
  F --> G["src/Writer/XLSX/Manager/WorksheetManager.php"]
```

## Trying it
Migrating from `box/spout:v3`: replace `box/spout` with `openspout/openspout` in `composer.json`, then `Box\Spout` with `OpenSpout` in the code.

## Cost and gotchas
Free. Requires PHP and Composer (missing from the prerequisites list). v4 introduced breaking changes: read the upgrade guide.

## What it is not
Not a calculation tool nor a formula engine: only reading and writing files. No start command in the README.

## Alternatives
`box/spout` (the original, of which this repository is the fork).

## For you
Ignore: useful only if you have PHP to process; on the Python side, pandas already reads these formats.
