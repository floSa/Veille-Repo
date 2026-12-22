# sumruler/typora-theme-phycat

> **Series of light and dark themes** for Typora, meant for people who write in Markdown.

## The problem
Typora's default themes barely distinguish heading levels, and HTML export sometimes loses the intended style.

## What it actually does
Provides CSS stylesheets: a light or dark base, then one file per palette (eight light and three dark announced). The style covers headings, lists, outline, code blocks and tasks. Numbering and background are set in the CSS. An HTML Theme Studio generates new palettes.

## How it is wired
```mermaid
flowchart TD
  ST["Phycat Theme Studio.html"] --> CH["phycat-cherry.css"]
  PL["phycat/phycat.light.css"] --> CH
  PD["phycat/phycat.dark.css"] --> VA["phycat-vampire.css"]
  CH --> DM["demo/demo-cherry.html"]
  VA --> DM
  DM --> DI["demo/index.html"]
```

## Trying it
No installation command. Download the released version, copy the `phycat` folder and the `.css` files into Typora's themes folder, then restart.
```bash
%appdata%\Typora\themes
```

## Cost and gotchas
Free. You need Typora, a separate piece of software. A numbering extension can upset the headings.

## What it is not
Neither an editor nor an extension adding features: only styling. The README only cites the Windows path.

## Alternatives
None mentioned in the README.

## For you
Skip unless you write your notes in Typora, since it only changes appearance.
