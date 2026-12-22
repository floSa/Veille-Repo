# segmentfault/HyperDown

> **A Markdown-to-HTML parser in PHP, written for the SegmentFault site.**

## The problem
SegmentFault judged the existing PHP parsers slow or hard to maintain.
Hence an in-house rewrite.

## What it actually does
Converts Markdown to HTML via `makeHtml`, in a single `Parser.php` class.
Handles headings, nested lists and quotes, code blocks, tables, footnotes.
A command-line interface exists (`cli.php`).

## How it is wired
```mermaid
flowchart TD
  CMP["composer.json"] --> P["Parser.php"]
  CLI["cli.php"] --> P
  RD["README.md exemple makeHtml"] --> P
  T["test/test.php"] --> P
```

## Trying it
No command documented. PHP usage: `$parser = new HyperDown\Parser; $html = $parser->makeHtml($text);`

## Cost and gotchas
Requires a PHP environment. License not identified by GitHub and last push in July 2025.

## What it is not
It is not an implementation declared CommonMark compliant.
No mention of sanitizing the produced HTML: do not assume it for untrusted input.

## Alternatives
Cited as existing, with no repository named: php-markdown, CommonMark for PHP, Parsedown.

## For you
Skip for a data or AI profile, since it is a PHP component unrelated to your pipelines.
