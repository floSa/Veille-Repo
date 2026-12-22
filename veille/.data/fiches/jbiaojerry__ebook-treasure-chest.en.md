# jbiaojerry/ebook-treasure-chest

> **Chinese catalog of download links** for ebooks, with online search.

## The problem
Finding a digital title across many sites takes time.

## What it actually does
Markdown files by category list links in epub, mobi and azw3.
Scripts convert them to JSON for browser-side search on GitHub Pages.
GitHub Actions workflows synchronize and regenerate the site.

## How it is wired
```mermaid
flowchart TD
  S["sync_all_books.py"] --> M["md/"]
  M --> P["parse_md_to_json.py"]
  P --> J["docs/books.json"]
  G["generate_index.py"] --> H["docs/index.html"]
  H --> Se["docs/search.js"]
  Se --> J
```

## Trying it
No documented command: use the GitHub Pages page or Ctrl+F.

## Cost and gotchas
Free, but no declared license. The README covers most books from paid platforms: the copyright situation is very doubtful.

## What it is not
Not a legal library nor an authorized dataset.
The repository does not state the origin of the linked files.

## Alternatives
not documented

## For you
Skip: book links with uncertain rights, not to be used either as reading material or as a training corpus.
