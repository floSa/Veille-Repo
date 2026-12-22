# apache/poi

> **Java library** for reading and writing Microsoft Office files, for JVM developers.

## The problem
Binary Office and OOXML formats are complex to parse or produce by hand.

## What it actually does
Reads and writes Excel (HSSF, XSSF, SXSSF), PowerPoint and Word.
Also handles Outlook, Visio, Publisher and the OLE2 file system.
The Excel API is the most mature; Word and PowerPoint are still being worked on according to the README.

## How it is wired
```mermaid
flowchart TD
  POI["poi - POIFS HSSF"] --> SCR["poi-scratchpad - binaires Word Visio"]
  POI --> OOX["poi-ooxml - XSSF XWPF XSLF"]
  OOX --> LITE["poi-ooxml-lite"]
  OOX --> FULL["poi-ooxml-full"]
  INT["poi-integration"] --> TD["test-data"]
  FUZZ["poi-fuzz"] --> TD
```

## Trying it
```bash
./gradlew jar
```

## Cost and gotchas
Java 11 required for the trunk branch (6.0.0), Java 8 for versions 4 and 5. The license is not identified in the catalogue: check the repository file.

## What it is not
Not a Python library.
Not an Office engine: coverage varies with format and component.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it if an ingestion chain runs on the JVM: useful for extracting Office workbooks and documents, useless in a pure Python project.
