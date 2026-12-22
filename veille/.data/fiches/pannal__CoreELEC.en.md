# pannal/CoreELEC

> **Customised Kodi distribution for Amlogic boxes, mainly with the S922X chip.**

## The problem
The base distributions do not carry all the recent Kodi improvements on these boxes.

## What it actually does
Derives from the U3k B11 version: Kodi 21.3 with backports, FFmpeg 8.1.2, Python 3.13.
The core packages are compiled from local copies of the sources.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> K["Kodi"]
  K --> F["FFmpeg"]
  K --> P["Amlogic-ce"]
  D["addon docker default.py"] --> M["dockermon.py"]
  O["obu_util.c"] --> B["bitreader_buffer.h"]
```

## Trying it
```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-ng ARCH=arm make release
```

## Cost and gotchas
Without the three variables, the build targets something else; the first build adds about an hour.
The RAM required is an estimate: the README gives no figure.

## What it is not
Not the official CoreELEC.
The README declares GPLv2 for submitted code, but no license is detected.

## Alternatives
No alternative repository named with a link; CPM and U3k are the lineages cited.

## For you
Skip: media player firmware, unrelated to your data projects.
