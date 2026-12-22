---
schema: 1
depot: liquidslr/system-design-notes
source_readme_sha: 955ff40f792461a1
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# liquidslr/system-design-notes

> **Notes de lecture** sur la conception de systèmes, pour préparer des entretiens ou réviser.

## Le problème
Les livres de conception de systèmes sont longs à relire.
On veut retrouver vite le raisonnement d'un cas.

## Ce que ça fait vraiment
Résume les deux volumes de « System Design Interview », un dossier par chapitre.
Va des bases (mise à l'échelle, estimation) aux briques puis aux cas : YouTube, stockage type S3, paiement.
Ajoute des liens vers des articles d'ingénierie.

## Comment c'est branché
```mermaid
flowchart TD
  R["Readme.md"] --> S["01. Scaling"]
  S --> F["03. System Design Framework"]
  F --> L["04. Rate Limiter"]
  L --> K["06. Key-Value Store"]
  K --> M["19. Distributed Message Queue"]
  M --> O["24. S3-like Object Storage"]
```

## Essayer
Aucune commande documentée : on lit les fichiers ou le site lié.

## Coût et pièges
Gratuit. Le README dit les notes en cours de rédaction.
Aucune licence, et le contenu dérive d'un livre protégé.

## Ce que ce n'est pas
Pas le livre ni une référence de production.
Aucun code exécutable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : les chapitres sur files de messages et agrégation d'événements servent à penser une plateforme de données.

