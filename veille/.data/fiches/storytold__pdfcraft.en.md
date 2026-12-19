# storytold/pdfcraft

> Native PDF reader and editor written in Rust, for reading, organising, merging and protecting PDFs offline.

## The problem
Full-featured PDF tools are often paid, online or closed, and hard to drive by script.

## What it actually does
Faithful rendering (typography, CJK, transparency), search, page organisation, merge and split, comments, forms, layers, encryption up to AES-256, OCR with a verification screen. Everything goes through a JSON tool table reachable via CLI, an opt-in MCP server or a Rust API. The README calls itself alpha, about 55% ready for everyday use.

## How it is wired
```mermaid
flowchart TD
  UI["pdfcraft-ui-egui"] --> EN["pdfcraft-engine"]
  AU["pdfcraft-automation : CLI et MCP"] --> EN
  EN --> OR["pdfcraft-organize"]
  EN --> RN["pdfcraft-render"]
  EN --> CO["pdfcraft-cos"]
  CO --> CR["pdfcraft-crypt et pdfcraft-filters"]
```

## Trying it
```bash
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli text paper.pdf --page 3
```

## Cost and gotchas
Free, no account or telemetry. Building requires Rust 1.95+. The MCP server is opt-in and has no network port. The README provided is truncated in the Downloads section.

## What it is not
Not an Office document converter (absent) nor a reliable editor of existing text. Rendering still relies on the `hayro` crate, hence "borrowed".

## Alternatives
The README cites qpdf and poppler as verification references, not as alternatives.

## For you
Watch: text extraction and MCP help feed document pipelines, but the tool is young.
