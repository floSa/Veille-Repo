---
schema: 1
depot: swaywm/sway
source_readme_sha: 867f1e6e7677a4e5
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# swaywm/sway

> **Compositeur Wayland** à mosaïque, compatible i3, pour utilisateurs Linux qui pilotent au clavier.

## Le problème
Les utilisateurs d'i3, lié à X11, n'ont pas d'équivalent direct sous Wayland.

## Ce que ça fait vraiment
Gère fenêtres, espaces de travail et conteneurs, et lit un fichier de configuration i3 tel quel.
Traite clavier et souris ; `swaymsg`, `swaybar` et `swaynag` dialoguent par IPC.

## Comment c'est branché
```mermaid
flowchart TD
  MN["sway/main.c"] --> CFG["sway/config.c"]
  MN --> SV["sway/server.c"]
  SV --> TREE["sway/tree"]
  SV --> IN["sway/input"]
  SV --> IPC["ipc-server.c"]
  MSG["swaymsg/main.c"] --> IPC
  BAR["swaybar/bar.c"] --> IPC
```

## Essayer
```bash
meson setup build/
ninja -C build/
sudo ninja -C build/ install
```

## Coût et pièges
Gratuit, MIT. Il faut wlroots et d'autres dépendances ; préférer le paquet de la distribution.

## Ce que ce n'est pas
Pas un environnement de bureau complet.
Pas utilisable sous X11.

## Alternatives
- i3 : le modèle d'origine, si tu restes sous X11.

## Pour toi
À ignorer pour ton métier, car c'est un choix de confort de bureau sans effet sur tes pipelines.

