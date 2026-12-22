# OI-wiki/OI-wiki

> **Community wiki** in Chinese on competitive programming, for beginners and competitors.

## The problem
Contest algorithm courses are scattered and lack a progression.

## What it actually does
Organises Markdown pages by topic: mathematics, data structures, graphs, dynamic programming.
MkDocs turns them into a static site.
Scripts install the theme, post-process the HTML and check the content.

## How it is wired
```mermaid
flowchart TD
  D["docs"] --> M["mkdocs.yml"]
  P["scripts/pre-build"] --> M
  H["hooks/on_env.py"] --> M
  C["scripts/checker"] --> M
  M --> O["scripts/post-build"]
  L["scripts/linter"] --> T["test/linter"]
```

## Trying it
```bash
git clone https://github.com/OI-wiki/OI-wiki.git --depth=1
cd OI-wiki
pip install uv
uv sync --index-url https://pypi.tuna.tsinghua.edu.cn/simple/
uv run mkdocs serve -v
```

## Cost and gotchas
Free to read online; locally, Python, uv and a theme to install.
The README announces share-alike with attribution, but GitHub detects no licence.

## What it is not
Neither in French nor in English, and not a software engineering course.
Some pages remain incomplete according to the team.

## Alternatives
- CTF Wiki: the project that inspired it, security-oriented.

## For you
Watch: a reference for a specific algorithm, but the language limits everyday use.
