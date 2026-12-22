---
schema: 1
depot: caelestia-dots/caelestia
source_readme_sha: 636b697cf10e9e19
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# caelestia-dots/caelestia

> **Fichiers de configuration d'un bureau Hyprland** thématisé, pour utilisateurs d'Arch Linux.

## Le problème
Configurer un bureau Hyprland cohérent, application par application, prend beaucoup de temps.

## Ce que ça fait vraiment
La CLI installe les fichiers d'après `manifest.toml`.
La configuration Hyprland en Lua part de `hyprland.lua` et `variables.lua`.
fish, foot, nvim, zed, firefox et vscode reçoivent le même thème ; les personnalisations vont dans `~/.config/caelestia/`.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["manifest.toml"] --> HL["hypr/hyprland.lua"]
  MAN --> FISH["fish/config.fish"]
  MAN --> FOOT["foot/foot.ini"]
  HL --> VAR["variables.lua"]
  HL --> KEY["keybinds.lua"]
  KEY --> UTL["functions.lua"]
```

## Essayer
```sh
paru -S caelestia-cli
caelestia install
```

## Coût et pièges
Prévu pour Arch Linux ; aucun gestionnaire de connexion fourni.
Ne pas modifier `~/.config/hypr/`, sous peine de conflits aux mises à jour. L'ancien `install.fish` a été retiré.

## Ce que ce n'est pas
Pas le shell ni la CLI, qui vivent dans des dépôts séparés.
Ce n'est pas une distribution.

## Alternatives
caelestia-dots/shell : pour la seule interface de bureau.
caelestia-dots/cli : pour l'outil d'installation et de thème.

## Pour toi
Personnalisation de bureau sans lien avec la data ; à ne regarder que pour ton confort sous Arch.

