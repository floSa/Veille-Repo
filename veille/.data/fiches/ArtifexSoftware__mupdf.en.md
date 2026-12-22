# ArtifexSoftware/mupdf

> **C engine** for reading and converting PDF, XPS and e-books.

## The problem
Extracting, displaying or converting PDF documents requires a reliable, lightweight rendering engine.

## What it actually does
Rendering core in `source/fitz/`, with PDF, HTML and XPS parsers.
C API published in `include/mupdf/`.
Command-line tools in `source/tools/`, including `mutool`.
Java bindings, web version and OpenGL viewer.

## How it is wired
```mermaid
flowchart TD
  TOOLS["source/tools/"] --> INC["include/mupdf/"]
  INC --> FITZ["source/fitz/"]
  PDF["source/pdf/"] --> FITZ
  HTML["source/html/"] --> FITZ
  RES["resources/fonts/"] --> FITZ
  WASM["platform/wasm/"] --> INC
```

## Trying it
```bash
# Aucune commande dans le README : voir
# https://mupdf.readthedocs.io/en/latest/guide/install.html
```

## Cost and gotchas
AGPL-3.0: even an online service requires publishing the sources, otherwise a paid commercial license from Artifex.
Built from source according to the external documentation.

## What it is not
Not an OCR or structured-extraction tool for RAG on its own, according to the README.
Not permissive: check before any closed product.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a solid building block for PDF ingestion in a pipeline, provided you accept the AGPL.
