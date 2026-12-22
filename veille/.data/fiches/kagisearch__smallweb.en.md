# kagisearch/smallweb

> **Open list of feeds** from personal blogs, YouTube channels and comics, for curious readers.

## The problem
Personal posts go almost unnoticed in conventional search engines.

## What it actually does
Three text files list the feeds, with inclusion rules (content in English, human, ad-free, recent).
Scripts crawl them, a Flask application displays posts less than seven days old, and a browser extension gives the same feed. An OPML file and an RSS feed are available.

## How it is wired
```mermaid
flowchart TD
  SW["smallweb.txt"] --> CR["crawl.sh"]
  YT["smallyt.txt"] --> CR
  CR --> PR["process.sh"]
  PR --> SWP["sw.py"]
  SWP --> TPL["river.html"]
  BG["background.js"] --> SWP
```

## Trying it
```bash
awk -F/ '{print $3}' smallweb.txt | sort | uniq -d
```
The README does not document how to launch the application.

## Cost and gotchas
Free. To submit your own site, you must add at least two other sites in the same commit.

## What it is not
It is not a multilingual aggregator: only English is accepted.
The list is not exhaustive and the display excludes sites that refuse iframes.

## Alternatives
- outcoldman/hackernews-personal-blogs: cited as a source, more focused on Hacker News.
- rushter/data-science-blogs: cited as a source, targeted at data science.

## For you
Watch it as a monitoring source and as a corpus of human-written posts for a RAG test, respecting authors' rights.
