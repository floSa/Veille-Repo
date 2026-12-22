# Decimation/SmartImage

> **Reverse image search** across several engines, in the console or with a graphical interface.

## The problem
Finding the source of an image means submitting it engine by engine.

## What it actually does
Sends the image to a hosting service, then queries the search engines and aggregates the results.
Input by text, drag and drop, clipboard, context menu or command line.
Three interfaces: console, WPF and Avalonia.

## How it is wired
```mermaid
flowchart TD
  RDX["SmartImage.Rdx console"] --> SC["SearchClient.cs"]
  UI["SmartImage.UI WPF"] --> SC
  SC --> UP["Engines/Upload"]
  UP --> SE["Engines/Search"]
  SE --> RES["SearchResult.cs"]
  SE --> FS["FlareSolverrClient.cs"]
```

## Trying it
No documented command; the README points to the wiki.

## Cost and gotchas
The image is uploaded to a third party: avoid for confidential images.
No licence declared, reuse of the code is not authorised by default.

## What it is not
It is not a local search engine or an image similarity model.
It depends on the availability of external engines.

## Alternatives
None cited in the README.

## For you
Skip it, as it cannot be reused in a pipeline without a licence and relies on third-party services.
