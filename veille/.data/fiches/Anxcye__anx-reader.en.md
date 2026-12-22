# Anxcye/anx-reader

> **Cross-platform e-reader with an AI assistant, for readers who annotate their digital books.**

## The problem
Common e-readers separate reading, notes and questions to an AI, and sync poorly across devices.
Passages get copied by hand.

## What it actually does
Reads EPUB, MOBI, AZW3, FB2, TXT and PDF, and syncs books, notes and progress over WebDAV.
The AI assistant summarizes, translates, produces mind maps; the code targets OpenAI, Claude, Gemini and DeepSeek.
Notes exportable as TXT, Markdown and CSV; text-to-speech and reading statistics.

## How it is wired
```mermaid
flowchart TD
  UI["lib/page et lib/widgets"] --> PRO["lib/providers"]
  PRO --> AI["lib/service/ai"]
  PRO --> BOOK["lib/service/book"]
  PRO --> TRA["lib/service/translate"]
  BOOK --> DAO["lib/dao"]
  BOOK --> DAV["lib/utils/webdav"]
  BOOK --> JS["assets/foliate-js"]
```

## Trying it
```bash
flutter pub get
flutter gen-l10n
dart run build_runner build --delete-conflicting-outputs
flutter run
```

## Cost and gotchas
AI assumes your own key with a provider, with the associated bill; synchronization requires a WebDAV server.
Building from source requires Flutter, with possible version incompatibilities.

## What it is not
Not an online service nor a library of books.
The OPDS catalog is still under development.

## Alternatives
None cited in the README.

## For you
Worth watching if you read many technical articles and books: the Markdown export of notes fits into a knowledge base.
