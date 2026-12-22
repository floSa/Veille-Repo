---
schema: 1
depot: gnachman/iTerm2
source_readme_sha: 18c926fc1a17490c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# gnachman/iTerm2

> **Terminal pour macOS** remplaçant Terminal, avec intégration tmux et chat IA, pour développeurs.

## Le problème
Le terminal par défaut gère mal les sessions distantes, la recherche dans de nombreux onglets et l'automatisation.

## Ce que ça fait vraiment
Affiche les fenêtres tmux comme des fenêtres natives et restaure les sessions après un plantage.
L'intégration shell suit commandes, dossiers et hôtes.
Des déclencheurs par regex, des profils automatiques et une API Python permettent d'automatiser.
Un chat LLM intégré peut lire le terminal et lancer des commandes.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["sources : cœur"] --> MET["sources/MetalRenderer"]
  SRC --> AIT["sources/AITerm"]
  SRC --> BRO["sources/Browser"]
  TP["ThirdParty"] --> SRC
  IT2["it2cli/Sources"] --> API["api/library"]
  COMP["Companion : app iOS"] --> API
```

## Essayer
```bash
git clone https://github.com/gnachman/iTerm2.git
make setup
make paranoid-deps
make
make run
```

## Coût et pièges
Gratuit ; macOS seulement. Compiler installe Homebrew, Xcode et Rust : préférer le binaire. Le chat IA touche le contenu du terminal, à configurer avec prudence.

## Ce que ce n'est pas
Pas multiplateforme.
Les tickets se gèrent sur GitLab, pas sur GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu travailles sur Mac avec des serveurs distants, car l'intégration tmux sert les entraînements longs ; sinon sans objet.

