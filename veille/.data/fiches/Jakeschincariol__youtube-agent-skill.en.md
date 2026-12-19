# Jakeschincariol/youtube-agent-skill

> Eleven Claude skills to prepare scripts, titles, thumbnails, editing and analysis for a YouTube channel.

## The problem
Running a channel involves many repetitive tasks: hooks, titles, chapters, comment triage, reading retention.

## What it actually does
Eleven commands (`/yt-script`, `/yt-package`, `/yt-edit`, `/yt-retention`, `/yt-shorts`, `/yt-audit`...). Six dependency-free Python tools: hook score, title/thumbnail pairing check, cut list from a transcript, validated chapters, retention analysis, outlier video spotting. Each skill reads a `voice.md` file that describes your voice. Nothing is published: you publish yourself.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  VOICE["voice.md"] --> SK["Skills yt-*"]
  SK --> PY["Outils Python"]
  PY --> HS["hookscore.py"]
  PY --> RT["retention.py"]
  SK --> OUT["Bloc à copier"]
```

## Trying it
```bash
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
python3 skills/yt-script/hookscore.py --hook "one line"
```

## Cost and gotchas
Free, no key. Python 3 for the tools. Ten minutes to spend on `voice.md`. `hookscore.py` is a heuristic calibrated on 74 hooks: a low score invites a rewrite, a high one promises nothing.

## What it is not
Not a publishing or scraping tool: it reads public lists and does not connect to your channel. Tags matter little, the README says so.

## Alternatives
No alternative named in the README.

## For you
Ignore: for YouTube content production, unrelated to data, AI or MLOps work.
