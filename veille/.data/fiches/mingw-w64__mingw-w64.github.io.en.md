# mingw-w64/mingw-w64.github.io

> Sources of the documentation site for the mingw-w64 compiler toolchain for Windows.

## The problem
The documentation of a community compiler must be correctable by everyone and published without manual steps.

## What it actually does
Markdown pages (getting started, build systems, tools) are compiled into a static site with zensical. Each commit on the `source` branch triggers publication on GitHub Pages.

## How it is wired
```mermaid
flowchart TD
  PY["pyproject.toml"] --> CFG["mkdocs.yml"]
  CFG --> IDX["web/index.md"]
  IDX --> MSYS["getting-started/msys2.md"]
  IDX --> CMAKE["build-systems/cmake.md"]
  CFG --> CSS["extra.css"]
  FONT["fonts/build.sh"] --> CSS
```

## Trying it
```bash
uv run zensical serve
```

## Cost and gotchas
Free. The Markdown understood by zensical differs a little from GitHub's: check the published rendering.

## What it is not
It is not the mingw-w64 compiler, only its site.

## Alternatives
None named in the README.

## For you
Ignore: only useful for contributing to this documentation.
