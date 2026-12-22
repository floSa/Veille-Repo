# vinceliuice/Colloid-icon-theme

> **Icon** and cursor **theme** for Linux desktops, with colour variants.

## The problem
The default icons of a Linux desktop do not always match the chosen palette.
Changing folder colours by hand is tedious.

## What it actually does
A script copies the theme into the user's icon directory.
Options choose the colour scheme (nord, dracula, gruvbox, catppuccin, etc.), the folder colour and variants.
Matching cursors are built separately.

## How it is wired
```mermaid
flowchart TD
  TUI["tui_installer.sh"] --> INS["install.sh"]
  INS --> IDX["src/index.theme"]
  INS --> LNK["links/"]
  INS --> ALT["alternative/"]
  CB["cursors/build.sh"] --> CFG["cursors/src/config/"]
  CFG --> CD["cursors/dist-dark/"]
```

## Trying it
```bash
./install.sh
./install.sh -s nord -t teal
./install.sh -h
```

## Cost and gotchas
Free. Local installation by default in `$HOME/.local/share/icons`.

## What it is not
Neither a window theme nor a desktop environment. Nothing for Windows or macOS.

## Alternatives
None named in the README.

## For you
Skip on the data and AI side, as it is purely cosmetic and has no effect on your work.
