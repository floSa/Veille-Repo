# brucemiller/LaTeXML

> **TeX and LaTeX converter** to XML, HTML, MathML, ePub or JATS.

## The problem
A LaTeX document cannot be published as is on the web with structured formulas.

## What it actually does
Interprets TeX and LaTeX with Perl bindings and produces XML, then HTML or MathML.
Tests compare each `.tex` with its expected `.xml`.

## How it is wired
```mermaid
flowchart TD
  L["bin/latexml"] --> PM["lib/LaTeXML.pm"]
  C["bin/latexmlc"] --> PM
  PM --> CORE["Core.pm"]
  CORE --> B["lib/LaTeXML/ bindings"]
  T["t/ tests"] --> CORE
```

## Trying it
No command documented in the README.

## Cost and gotchas
Written in Perl. License to be read in the dedicated file; 357 open tickets.

## What it is not
It is not a PDF compiler.

## Alternatives
None cited in the README.

## For you
Keep in mind for preparing a scientific corpus, as it preserves the structure of formulas.
