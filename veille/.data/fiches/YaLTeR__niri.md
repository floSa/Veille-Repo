---
schema: 1
depot: YaLTeR/niri
source_readme_sha: 9d348b089815d467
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

# YaLTeR/niri

> **Compositeur Wayland** qui range les fenêtres en colonnes défilantes, pour utilisateurs de Linux.

## Le problème
Les gestionnaires à tuiles classiques redimensionnent tout à chaque nouvelle fenêtre.
La disposition se perd vite.

## Ce que ça fait vraiment
Les fenêtres se placent sur une bande horizontale infinie, propre à chaque écran.
Espaces de travail dynamiques et verticaux, vue d'ensemble, capture d'écran intégrée, partage d'écran.
Onglets, gestes, animations avec shaders, configuration rechargée à chaud.
Xwayland passe par xwayland-satellite.

## Comment c'est branché
```mermaid
flowchart TD
  I["input/mod.rs"] --> N["niri.rs"]
  C["Clients Wayland"] --> H["handlers/mod.rs"]
  H --> N
  N --> L["layout/mod.rs"]
  L --> S["scrolling.rs"]
  N --> B["backend/mod.rs"]
  CF["niri-config"] --> N
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la page Getting Started.

## Coût et pièges
Il n'est pas un bureau complet : prévoir une barre et un shell comme DankMaterialShell ou Noctalia.
Pas de gestes sur écran tactile pour l'instant.

## Ce que ce n'est pas
Pas un environnement de bureau, et rien pour Windows ou macOS.
Rien à voir avec WSL tel que décrit dans ce README.

## Alternatives
- PaperWM : même principe au-dessus de GNOME Shell.
- karousel : équivalent sur KDE.
- Hyprland : propose un mode défilant intégré.

## Pour toi
À ignorer pour le travail data : c'est une préférence de poste Linux, sans effet sur tes projets.

