# ONLYOFFICE/web-apps

> **Web interface of the ONLYOFFICE office editors, for integration into other platforms.**

## The problem
Offering collaborative document editing in an application requires a complete interface.

## What it actually does
Contains the front end of the text, spreadsheet, presentation, PDF and form editors and the diagram viewer. Co-editing, comments and change tracking. Translated into 45 languages. The engine is in Document Server.

## How it is wired
```mermaid
flowchart TD
  CM["apps/common"] --> DE["apps/documenteditor"]
  CM --> SS["apps/spreadsheeteditor"]
  CM --> PE["apps/presentationeditor"]
  CM --> PD["apps/pdfeditor"]
  TR["translation/convert_translation.py"] --> DE
  TS["test/unit-tests"] --> CM
```

## Trying it
No documented commands: compilation goes through the `build_tools` repository.

## Cost and gotchas
Useless on its own: Document Server is needed. The AGPL licence imposes obligations if you modify and expose the service.

## What it is not
It is not the complete suite nor the conversion and collaboration engine.

## Alternatives
None cited in the README.

## For you
Skip: an office front end to handle only if you integrate ONLYOFFICE into a product.
