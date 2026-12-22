# libretro-thumbnails/libretro-thumbnails

> **Collection of game thumbnails** for RetroArch, arranged in one subrepository per console.

## The problem
Without images, RetroArch game lists are hard to browse.

## What it actually does
Gathers box art, logos, screenshots and title screens named after the game. The parent repository points to the subrepositories; scripts update them and build the indexes. Rules govern contributions.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> UM["update_modules.sh"]
  MK --> GM[".gitmodules"]
  UM --> GM
  GM --> SUB["Sous-dépôts par console"]
  SUB --> RET["Dossier thumbnails de RetroArch"]
```

## Trying it
```bash
cd ~/.config/retroarch
git clone --recursive --depth=1 http://github.com/libretro-thumbnails/libretro-thumbnails.git thumbnails
git submodule update --recursive --remote --init --force
```

## Cost and gotchas
A full clone of all the submodules is large. The thumbnail server updates about every two days.

## What it is not
Not a rights-free dataset: the artwork belongs to the publishers, and no license is declared.

## Alternatives
None cited in the README.

## For you
Skip it as an image corpus, since the rights on the artwork rule out comfortably turning it into a training set.
