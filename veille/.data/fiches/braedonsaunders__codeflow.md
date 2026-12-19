---
schema: 1
depot: braedonsaunders/codeflow
source_readme_sha: 69b1b5db19fcb61f
ecrite_le: 2026-12-19
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# braedonsaunders/codeflow

> Outil dans le navigateur qui cartographie l'architecture d'un dépôt GitHub ou d'un dossier local.

## Le problème
Arriver sur une base de code inconnue sans savoir quels fichiers dépendent de quoi, ni ce qu'un changement casse.

## Ce que ça fait vraiment
Analyse un dépôt (URL GitHub ou dossier local) et affiche un graphe de dépendances, l'impact d'un fichier modifié, les propriétaires d'après l'historique git et un score de santé A à F. Il repère aussi des secrets codés en dur, des `eval()` et des motifs de conception. Une action GitHub génère une carte SVG pour le README.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html (interface)"] --> B["API GitHub / fichiers locaux"]
  A --> C["Graphe D3"]
  D["cli/codeflow.mjs"] --> A
  E["card/lib/collect.js"] --> F["card/lib/analyzer.js"]
  F --> G["card/render/card.js"]
```

## Essayer
```bash
git clone https://github.com/braedonsaunders/codeflow.git
open index.html
npx codeflow .
```

## Coût et pièges
Gratuit, tout tourne dans le navigateur. Sans jeton GitHub, la limite est de 60 requêtes par heure. Un jeton avec portée `repo` est nécessaire pour les dépôts privés. Le README admet que l'analyse de dépendances est heuristique.

## Ce que ce n'est pas
Pas un analyseur statique rigoureux : il peut rater des imports dynamiques. Son scanner de sécurité ne remplace pas un outil dédié.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Adopter : à tester sur un dépôt ML hérité pour s'y repérer vite, sans rien installer ; garder en tête que les résultats sont indicatifs.

