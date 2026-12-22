# ChinaGodMan/UserScripts

> **Collection** of Tampermonkey user scripts, documented in Chinese, to customize websites.

## The problem
The small annoyances of a site (ads, layout, missing download) each need their own fix.
Writing or finding them one by one takes time.

## What it actually does
The README announces 85 scripts: GitHub, GreasyFork, Google, ChatGPT, YouTube, X, Bilibili, translation, adult sites.
Each script lives in its own folder with authors, changelog and multilingual READMEs.
Python scripts in `utils/` translate and generate the documentation.

## How it is wired
```mermaid
flowchart TD
  S1["github-clone-button"] --> D2["docs/ScriptsPath.json"]
  S2["twitter-media-downloader"] --> D2
  S3["web-clipper"] --> D2
  D2 --> D1["docs/README.md"]
  U1["utils/google_translate.py"] --> D3["docs/fr et docs/de"]
  CF["eslint.config.mjs"] --> S1
```

## Trying it
No documented command. Install the Tampermonkey extension, then click "Install" next to the script you want.

## Cost and gotchas
Free. The README acknowledges that many scripts come from the internet and have been barely modified.
Every script runs inside your pages: read its code before installing.

## What it is not
Not a single tool nor a library.
Some scripts circumvent site restrictions (copying, downloading), at your own risk with respect to their terms of use.

## Alternatives
- XIU2/UserScript: a collection from which the README reuses passages.

## For you
Skip it: nothing related to data or ML, and the mixed origin of the scripts requires a case-by-case audit.
