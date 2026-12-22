# MrOtherGuy/firefox-csshacks

> **Collection of CSS stylesheets** to modify the Firefox interface and its pages.

## The problem
Firefox offers no setting for many interface details.

## What it actually does
`chrome` styles for `userChrome.css` and `content` styles for `userContent.css`, combinable through `@import`.
`tags.csv` feeds a page for browsing by category.

## How it is wired
```mermaid
flowchart TD
  X1["userChrome_example.css"] --> C1["chrome/*.css"]
  X2["userContent_example.css"] --> T1["content/*.css"]
  K1["tags.csv"] --> K2["index.html"]
  K2 --> K3["selector.js"]
  C1 --> K1
  T1 --> K1
```

## Trying it
```bash
git clone https://github.com/MrOtherGuy/firefox-csshacks.git chrome
```

## Cost and gotchas
Enable `toolkit.legacyUserProfileCustomizations.stylesheets`. Tested mainly on Windows 10.

## What it is not
Not an extension nor a complete theme; the theme files are largely obsolete.

## Alternatives
None named in the README.

## For you
Browser comfort, unrelated to data.
