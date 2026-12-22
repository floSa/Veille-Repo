# zh-google-styleguide/zh-google-styleguide

> **Chinese translation** of Google's code style guides, unofficial.

## The problem
Chinese-speaking readers lack a version of Google's conventions in their language.

## What it actually does
Translates eight guides: C++, Objective-C, Python, Shell, JavaScript, TypeScript, HTML/CSS and Java.
Written in reStructuredText, assembled by Sphinx into HTML, CHM or PDF.
Published on ReadTheDocs.

## How it is wired
```mermaid
flowchart TD
  conf["conf.py"] --> idx["index.rst"]
  idx --> cont["contents.rst"]
  cont --> py["google-python-styleguide"]
  cont --> cpp["google-cpp-styleguide"]
  rtd[".readthedocs.yaml"] --> conf
```

## Trying it
No command documented: read online on ReadTheDocs.

## Cost and gotchas
Free, but no declared license. Last push in March 2025: the translation may lag behind the original.

## What it is not
Not a Google project or a code checking tool.
Chinese only.

## Alternatives
Google's official English guides, linked by the README, are the source to prefer.

## For you
Skip it: unless you have a Chinese-speaking team, the English guides and an automatic linter do the job better.
