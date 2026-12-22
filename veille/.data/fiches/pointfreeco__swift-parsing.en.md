# pointfreeco/swift-parsing

> Swift **library** for composing reversible parsers, for developers who transform raw data.

## The problem
In Swift, parsing formats is done case by case, with code that is hard to reuse.

## What it actually does
Assembles small parsers (`Parse`, `Many`, `OneOf`, `Prefix`) into complex ones.
Works on strings or UTF-8 bytes.
`ParserPrinter` enables the reverse operation: printing structured data back out. Benchmarks are provided.

## How it is wired
```mermaid
flowchart TD
  BLD["Builders"] --> PRS["ParserPrinters"]
  PRS --> PAR["Parser.swift"]
  PAR --> PP["ParserPrinter.swift"]
  PAR --> ERR["ParsingError.swift"]
  CNV["Conversions"] --> PP
  TST["Tests/ParsingTests"] --> PRS
```

## Trying it
No install command in the README: see the library documentation.

## Cost and gotchas
Free. Performance figures depend on the machine and the format; the example JSON parser is much slower than `JSONSerialization`.

## What it is not
Not a replacement JSON decoder or a data pipeline tool.
Swift only.

## Alternatives
- Consumer: another Swift parsing library cited.
- Sparse: likewise.
- SwiftParsec: likewise.

## For you
Skip it outside Swift development: in data or AI, format parsing is done in other languages.
