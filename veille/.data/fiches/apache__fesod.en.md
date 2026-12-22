# apache/fesod

> **Java library** for streaming spreadsheet read and write, incubating at Apache.

## The problem
Loading a whole large Excel file into memory with conventional tools can crash the application.

## What it actually does
Reads rows one by one through a listener and writes sheets from annotated classes. Builds on Apache POI. The `fesod-sheet` module carries the logic, with common modules and repackaged dependencies.

## How it is wired
```mermaid
flowchart TD
  APP["Application Java"] --> SHT["fesod-sheet"]
  SHT --> COM["fesod-common"]
  SHT --> SHD["fesod-shaded"]
  BOM["fesod-bom"] --> SHT
  BEN["fesod-benchmark"] --> SHT
```

## Trying it
No shell command. Maven dependency `org.apache.fesod:fesod-sheet:2.1.0-incubating`:
```gradle
implementation 'org.apache.fesod:fesod-sheet:2.1.0-incubating'
```

## Cost and gotchas
Free, Java 1.8 or later. If the project already ships POI, the relevant jars must be excluded.

## What it is not
It cannot be used from Python. "Incubating" status means the project is not yet fully endorsed by Apache.

## Alternatives
None named in the README.

## For you
Outside your Python stack; useful only if you have to ingest large Excel files in a Java service.
