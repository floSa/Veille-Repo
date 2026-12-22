# github/markup

> **Ruby gem** that converts markup formats to HTML, the first step of GitHub's rendering.

## The problem
A repository mixes Markdown, reStructuredText, AsciiDoc and other formats.
The right engine has to be chosen for each.

## What it actually does
Selects the library based on the extension and converts to HTML.
Delegates to gems (commonmarker, asciidoctor, org-ruby) or to external commands such as rest2html with docutils.
Also covers Textile, RDoc, Creole, MediaWiki and Pod.

## How it is wired
```mermaid
flowchart TD
  BN["bin/github-markup"] --> MK["markup.rb"]
  MK --> MS["markups.rb"]
  MS --> GI["gem_implementation.rb"]
  MS --> CI["command_implementation.rb"]
  MS --> MD["markdown.rb"]
  CI --> RS["rest2html"]
```

## Trying it
```bash
gem install github-markup
```

## Cost and gotchas
Free. Real requirement: Ruby, plus the gem or package specific to each format.
The library does not sanitize HTML: this must be done downstream.

## What it is not
Not the full GitHub rendering: highlighting, emoji and sanitization happen elsewhere.
Without sanitization, displaying its output as is exposes you to script injection.

## Alternatives
not documented in the README.

## For you
Skip in a Python project: only useful to reproduce multi-format rendering in Ruby.
