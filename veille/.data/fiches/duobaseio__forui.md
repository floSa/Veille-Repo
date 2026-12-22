---
schema: 1
depot: duobaseio/forui
source_readme_sha: a06eacd48318cca4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# duobaseio/forui

> **Bibliothèque de widgets** Flutter sobres inspirés de shadcn/ui, pour développeurs d'applications.

## Le problème
Les composants par défaut de Flutter imposent un style qu'il faut beaucoup retravailler.

## Ce que ça fait vraiment
Plus de cinquante widgets personnalisables, un éditeur de thème visuel et une CLI qui génère thèmes et styles.
Traductions, paquet `forui_hooks` pour Flutter Hooks et icônes séparées.
Testée contre chaque évolution de Flutter.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["forui_cli"] --> FU["forui/lib"]
  CRE["create/lib"] --> FU
  HK["forui_hooks"] --> FU
  FU --> FT["forui/test"]
  FU --> FE["forui/example"]
  SN["docs_snippets"] --> DOC["docs"]
```

## Essayer
Aucune commande d'installation dans le README. La version de nuit s'ajoute dans `pubspec.yaml` via la branche `nightly`.
```bash
flutter --version
```

## Coût et pièges
Gratuit, licence à vérifier. La version 0.26.0 ou plus exige Flutter 3.47.0 ou plus.
Les builds de nuit ne sont pas garantis stables.

## Ce que ce n'est pas
Pas une application ni un framework complet : uniquement l'interface.
Version encore en 0.x : des ruptures d'API restent possibles.

## Alternatives
- shadcn-ui/ui : l'inspiration, à préférer pour une interface web React plutôt que Flutter.

## Pour toi
À ignorer en data / MLOps : utile seulement si tu construis une application Flutter.

