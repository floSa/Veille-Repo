# vinceliuice/grub2-themes

> **Graphical themes for the GRUB boot loader**, intended for Linux users.

## The problem
The GRUB boot screen is austere and tedious to dress up by hand for each resolution.

## What it actually does
`install.sh`, or the `flake.nix` module, picks the configuration suited to the resolution.
Copies PF2 fonts and backgrounds into the themes folder.
Four themes (tela, vimix, stylish, whitesur), resolutions from 1080p to 4k and custom resolution.

## How it is wired
```mermaid
flowchart TD
  NIX["flake.nix"] --> SH["install.sh"]
  SH --> T1["theme-1080p.txt"]
  SH --> T2["theme-2k.txt"]
  SH --> T4["theme-4k.txt"]
  MK["makefont.sh"] --> FONT["dejavu_sans_16.pf2"]
  SH --> FONT
```

## Trying it
```sh
sudo ./install.sh -t tela -s 2k
sudo ./install.sh -r -t tela
```

## Cost and gotchas
Runs as root and touches the boot process: check it first. ImageMagick is required for a custom background.
On NixOS you need to enable flakes, still flagged as unstable.

## What it is not
Not a boot loader: only its appearance.

## Alternatives
None named in the README.

## For you
Pure decoration, with no data or AI use.
