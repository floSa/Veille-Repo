---
schema: 1
depot: karinushka/paneru
source_readme_sha: 5509c05cbbbc0acb
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# karinushka/paneru

> **Gestionnaire de fenêtres** macOS sur bande défilante, pour utilisateurs au clavier et au pavé tactile.

## Le problème
Les gestionnaires en mosaïque redimensionnent les fenêtres à chaque ouverture, pénible sur petit ou très grand écran.

## Ce que ça fait vraiment
Range les fenêtres sur une bande infinie vers la droite, une par écran : ouvrir une fenêtre ne redimensionne pas les autres.
Configuration en TOML ou en Lua, rechargée à chaud, restauration de session au démarrage.
Commandes et état JSON accessibles en ligne de commande, pour les scripts et barres d'état.

## Comment c'est branché
```mermaid
flowchart TD
  cl["client.rs"] --> cm["commands.rs"]
  cf["config.rs"] --> lu["lua/api.rs"]
  cm --> ec["ecs/"]
  lu --> ec
  ec --> pf["platform/"]
  cm --> ty["types/"]
```

## Essayer
```bash
brew install paneru
paneru install
paneru start
paneru send-cmd window focus east
paneru query state --json
```

## Coût et pièges
Gratuit, MIT. Accès Accessibilité obligatoire ; activer « Displays have separate spaces ».
Plusieurs écrans côte à côte posent problème : les disposer l'un au-dessus de l'autre. Utilise des fonctions non documentées de macOS.

## Ce que ce n'est pas
Pas un gestionnaire pour Linux ou Windows. Les espaces virtuels sont expérimentaux.
Une fine bande des fenêtres hors écran reste visible.

## Alternatives
- YaLTeR/niri : même modèle sur Wayland, sous Linux.
- mogenson/PaperWM.spoon : défilement via Hammerspoon.
- koekeishiya/yabai : gestionnaire macOS plus classique.

## Pour toi
À ignorer pour la data / IA : confort de poste macOS, à essayer seulement si tu vis en fenêtres multiples.

