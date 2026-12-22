---
schema: 1
depot: ONLYOFFICE/web-apps
source_readme_sha: 397d16b3a8892f61
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# ONLYOFFICE/web-apps

> **Interface web des éditeurs bureautiques ONLYOFFICE, pour l'intégrer dans d'autres plateformes.**

## Le problème
Offrir l'édition collaborative de documents dans une application demande une interface complète.

## Ce que ça fait vraiment
Contient le front des éditeurs de texte, tableur, présentation, PDF, formulaires et visionneuse de diagrammes. Co-édition, commentaires et suivi des modifications. Traduit en 45 langues. Le moteur est dans Document Server.

## Comment c'est branché
```mermaid
flowchart TD
  CM["apps/common"] --> DE["apps/documenteditor"]
  CM --> SS["apps/spreadsheeteditor"]
  CM --> PE["apps/presentationeditor"]
  CM --> PD["apps/pdfeditor"]
  TR["translation/convert_translation.py"] --> DE
  TS["test/unit-tests"] --> CM
```

## Essayer
Aucune commande documentée : la compilation passe par le dépôt `build_tools`.

## Coût et pièges
Inutile seul : il faut Document Server. La licence AGPL impose des obligations si tu modifies et exposes le service.

## Ce que ce n'est pas
Ce n'est pas la suite complète ni le moteur de conversion et de collaboration.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : front bureautique à manipuler seulement si tu intègres ONLYOFFICE dans un produit.

