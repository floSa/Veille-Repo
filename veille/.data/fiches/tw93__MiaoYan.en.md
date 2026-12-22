# tw93/MiaoYan

> **Native, local Markdown note editor for macOS, with preview and a command line.**

## The problem
Web-based note applications are heavy and lock data into an account.
An agent or a script has poor access to it.

## What it actually does
Edits a folder of Markdown files with side-by-side preview, wiki links, LaTeX, Mermaid and a presentation mode.
Version history.
The `miao` command searches, creates and displays notes; an agent skill is provided.

## How it is wired
```mermaid
flowchart TD
  VC["ViewController.swift"] --> ED["EditTextView.swift"]
  ED --> NOTE["Note.swift"]
  NOTE --> STO["Storage.swift"]
  VC --> PRV["MPreviewView.swift"]
  PRV --> WEB["DownView.bundle"]
  NOTE --> CORE["MiaoYanCore"]
```

## Trying it
```bash
brew install --cask miaoyan
miao search <query>
npx skills add tw93/MiaoYan/skills/miaoyan -g
```

## Cost and gotchas
Paid on the Mac App Store, free through Homebrew or DMG; macOS 12 minimum.
Sync depends on your own cloud client.

## What it is not
No WYSIWYG editing.
Not available on Linux or Windows.

## Alternatives
None cited as a competing choice; fsnotes served as a structural reference.

## For you
Worth watching if you work on a Mac: notes as files an agent can read beat a closed database.
