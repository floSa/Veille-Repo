---
schema: 1
depot: mantrakp04/ardia
source_readme_sha: 980eab267508fdc1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# mantrakp04/ardia

> **Navigateur macOS sur Chromium** avec barre latérale inspirée d'Arc et Dia.

## Le problème
Les navigateurs à barre latérale sont propriétaires ou abandonnent les extensions et DevTools de Chrome.

## Ce que ça fait vraiment
Chromium patché avec services Google retirés et uBlock Origin intégré.
Profils séparés, vues fractionnées, import depuis d'autres navigateurs.
Synchronisation chiffrée via ton iCloud Drive.

## Comment c'est branché
```mermaid
flowchart TD
  PA["engine/patches"] --> CH["engine/chromium apply.sh"]
  CH --> EAC["engine/ardiacore"]
  EAC --> PKG["packages/ardiacore"]
  PKG --> APP["apps/browser"]
  REL["scripts/release"] --> APP
```

## Essayer
```bash
brew install mantrakp04/tap/ardia
```

## Coût et pièges
macOS 14 et Apple Silicon uniquement. Compiler le moteur prend environ 2 heures.
Netflix et les DRM passent par WebKit ; projet de juin 2026 avec 476 tickets ouverts.

## Ce que ce n'est pas
Ce n'est pas un navigateur avec IA : la parité avec Dia l'exclut.
Pas de version Intel, Windows ou Linux.

## Alternatives
Aucune citée comme remplaçante dans le README.

## Pour toi
À surveiller si tu es sur Mac, mais un navigateur jeune porté par une personne demande de la prudence pour les mots de passe.

