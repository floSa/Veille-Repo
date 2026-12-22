---
schema: 1
depot: ratatui/ratatui
source_readme_sha: 8042844472118997
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ratatui/ratatui

> **Crate Rust** pour construire des interfaces texte dans le terminal, tableaux de bord compris.

## Le problème
Dessiner des interfaces dans un terminal à la main, avec mise en page et rafraîchissement, est fastidieux.

## Ce que ça fait vraiment
Elle fournit un modèle de rendu par image avec widgets prêts (graphiques, tableaux, listes) et des macros.
Le code est réparti en crates : cœur, widgets, macros et adaptateurs Crossterm, Termion, Termwiz.
Des modèles de projet permettent de démarrer.

## Comment c'est branché
```mermaid
flowchart TD
  A["ratatui"] --> C["ratatui-core"]
  A --> M["ratatui-macros"]
  C --> W["ratatui-widgets"]
  A --> X["ratatui-crossterm"]
  A --> T["ratatui-termion"]
  A --> Z["ratatui-termwiz"]
  E["examples/"] --> A
```

## Essayer
```bash
cargo install --locked cargo-generate
cargo generate ratatui/templates
```

## Coût et pièges
Gratuit sous MIT. Nécessite la chaîne Rust.
La boucle d'événements reste à écrire avec le backend choisi.

## Ce que ce n'est pas
Pas un framework applicatif complet ni une bibliothèque pour d'autres langages.
Pas d'interface graphique : terminal uniquement.

## Alternatives
- Cursive : bibliothèque TUI de style ncurses.
- iocraft : bibliothèque TUI déclarative.

## Pour toi
À surveiller : bon choix pour un moniteur d'entraînement ou de pipelines en terminal, si tu écris du Rust.

