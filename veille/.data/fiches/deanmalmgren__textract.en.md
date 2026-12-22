# deanmalmgren/textract

> **Python library** that extracts text from many document formats.

## The problem
Each format (PDF, DOCX, image, audio) requires its own tool and its own way of calling it.
Otherwise you have to write a dispatcher by hand before any analysis.

## What it actually does
A command-line entry point (`cli.py`) or the Python API picks a parser based on the extension.
Each parser in `textract/parsers` relies on external tools via `utils.py`.
Tests compare the obtained text to reference files.

## How it is wired
```mermaid
flowchart TD
  CLI["textract/cli.py"] --> INIT["textract/__init__.py"]
  INIT --> PINIT["parsers/__init__.py"]
  PINIT --> PDF["pdf_parser.py"]
  PINIT --> DOCX["docx_parser.py"]
  PINIT --> IMG["image.py"]
  PINIT --> AUD["audio.py"]
  PDF --> UTILS["parsers/utils.py"]
```

## Trying it
No command documented in the README; it points to the full documentation.

## Cost and gotchas
Free, but the parsers depend on system programs to install depending on the format.
61 open issues in the catalogue.

## What it is not
Not a structure extractor: it returns text, with no guarantee on tables or layout.
The README itself is nearly empty, with badges pointing to Travis CI.

## Alternatives
None named in the README.

## For you
Keep it in mind for ingesting mixed documents in RAG, after a test on your own files since layout is not promised.
