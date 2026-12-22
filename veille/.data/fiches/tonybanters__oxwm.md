---
schema: 1
depot: tonybanters/oxwm
source_readme_sha: badde0f8653c63ba
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# tonybanters/oxwm

> **Gestionnaire** de fenêtres X11 en Zig, inspiré de dwm, configurable en Lua.

## Le problème
dwm impose de modifier le code puis recompiler à chaque réglage.
OXWM remplace cela par un fichier Lua rechargé à chaud.

## Ce que ça fait vraiment
Tuilage maître/pile, grille, monocle, défilement et spirale, avec étiquettes et multi-écran.
Barre d'état intégrée à blocs, raccourcis en séquence, règles de fenêtres.
L'état des étiquettes survit au redémarrage grâce aux propriétés X11.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.zig"] --> CFG["src/config/config.zig"]
  CFG --> LU["src/config/lua.zig"]
  XE["src/x11/events.zig"] --> HA["src/wm/handlers.zig"]
  HA --> AC["src/wm/actions.zig"]
  AC --> CL["src/client.zig"]
  CL --> LA["src/layouts"]
```

## Essayer
```sh
git clone https://github.com/tonybanters/oxwm
cd oxwm
zig build -Doptimize=ReleaseSmall --prefix /usr
oxwm --init
```

## Coût et pièges
Gratuit, mais il faut Zig et les bibliothèques X11 à la compilation, sauf via nixpkgs ou AUR.

## Ce que ce n'est pas
Pas un compositeur Wayland : X11 uniquement.
Pas un environnement de bureau complet ; capture d'écran et lanceur reposent sur maim et dmenu.

## Alternatives
Non documenté dans le README au-delà de dwm, cité comme inspiration.

## Pour toi
À ignorer pour ton métier : c'est une préférence d'environnement de bureau Linux, sans effet sur les chaînes data ou IA.

