---
schema: 1
depot: buresdv/Cork
source_readme_sha: ced06a3f3d1cf84b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# buresdv/Cork

> **Interface graphique SwiftUI** pour Homebrew, destinée aux utilisateurs de macOS.

## Le problème
Savoir quels paquets ont été installés volontairement, de quoi ils dépendent et les mettre à jour un par un est pénible en ligne de commande.

## Ce que ça fait vraiment
Liste les paquets, distingue les installations voulues des dépendances et permet des mises à jour sélectives.
Gère les services Homebrew, vide le cache, met à jour depuis la barre de menus et permet d'étiqueter des paquets.
Les vues interrogent les modèles de paquets, qui lancent `brew` et lisent sa sortie.

## Comment c'est branché
```mermaid
flowchart TD
  A1["Cork/CorkApp.swift"] --> A2["Cork/ContentView.swift"]
  A2 --> A3["Sidebar View.swift"]
  A3 --> M1["Modules/Packages/PackagesModels"]
  M1 --> L1["Brew Interface.swift"]
  L1 --> M2["Shell Commands.swift"]
  A1 --> A4["Settings View.swift"]
  A4 --> M3["Modules/Shared/Defaults"]
```

## Essayer
```bash
git clone https://github.com/buresdv/Cork.git && cd Cork && git checkout ; mise exec tuist@4.208.0 -- tuist install && mise exec tuist@4.208.0 -- tuist generate --no-binary-cache
```

## Coût et pièges
Binaire précompilé à 25 €, ou gratuit en contribuant. Compiler exige macOS Ventura, Xcode 16, Git, Homebrew et Tuist via Mise.
Il faut choisir le schéma `Self-Compiled`, sinon une licence est demandée.

## Ce que ce n'est pas
Ce n'est pas un remplaçant de Homebrew : il le pilote.
Aucune version Linux ou Windows n'est décrite. La licence n'est pas reconnue par GitHub, à lire avant réutilisation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si tu travailles sur macOS et gères beaucoup de paquets ; sinon rien à en tirer pour le métier data.

