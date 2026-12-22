# SpartnerNL/Laravel-Excel

> **Laravel wrapper** around PhpSpreadsheet for exporting and importing workbooks.

## The problem
Handling PhpSpreadsheet by hand on large volumes exhausts memory and lengthens web requests.

## What it actually does
Exports collections, queries or Blade views to Excel or CSV.
Splits queries into chunks and can queue exports.
Imports into Eloquent models through chunked reading and batch inserts.
Behaviour is chosen through the interfaces in `src/Concerns`.

## How it is wired
```mermaid
flowchart TD
  FAC["Facades/Excel.php"] --> EXC["Excel.php"]
  EXC --> WRI["Writer.php"]
  EXC --> RDR["Reader.php"]
  WRI --> QW["QueuedWriter.php"]
  RDR --> CR["ChunkReader.php"]
  RDR --> MI["ModelImporter.php"]
  CON["Concerns"] --> WRI
```

## Trying it
No command documented in the README: the full documentation is on the project's site.

## Cost and gotchas
Free. You need a PHP Laravel application, and a queue system for background processing.

## What it is not
Not a data analysis tool nor a library outside Laravel.
The reading and writing engine remains PhpSpreadsheet.

## Alternatives
No alternative named in the README.

## For you
Skip, since it is tied to PHP and Laravel while pandas covers these needs in a data stack.
