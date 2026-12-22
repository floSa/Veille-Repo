# sepinf-inc/IPED

> Digital evidence analysis software, for investigators and forensic experts.

## The problem
Sorting large seized volumes by hand is impractical.
You need to index, deduplicate and search reproducibly.

## What it actually does
It processes disk images from the command line, indexes contents and metadata and recovers deleted files.
It adds OCR, audio transcription, face recognition, named entities and communication graphs.
The interface lets you search, bookmark and produce reports.

## How it is wired
```mermaid
flowchart TD
  ev["Image disque"] --> eng["iped-engine"]
  eng --> par["iped-parsers"]
  eng --> car["iped-carvers"]
  eng --> app["iped-app"]
  eng --> geo["iped-geo"]
  app --> view["iped-viewers"]
```

## Trying it
```bash
git clone https://github.com/sepinf-inc/IPED.git
cd IPED
mvn clean install
```

## Cost and gotchas
Java JDK 11 with JavaFX and Maven; Linux requires compiling Sleuthkit. The main branch is unstable, and remote transcription goes through Azure or Google.

## What it is not
Not a media acquisition tool nor a Python library.
PhotoDNA is reserved for law enforcement.

## Alternatives
None named in the README.

## For you
Skip unless you have an investigation engagement; the multi-format indexing pipeline is still an example worth reading.
