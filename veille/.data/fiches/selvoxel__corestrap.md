---
schema: 1
depot: selvoxel/corestrap
source_readme_sha: a5e5685089e3333b
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# selvoxel/corestrap

> Remplaçant tiers du lanceur de Roblox (ex-Bloxstrap) qui ajoute des réglages et des correctifs, pour joueurs Windows.

## Le problème
Le lanceur officiel de Roblox offre peu de réglages de lancement et d'apparence.

## Ce que ça fait vraiment
Un amorceur Windows en WPF qui remplace celui de Roblox. Le README ne détaille pas les fonctions : il renvoie au site corestrap.app, au wiki et à la FAQ. Il annonce que Bloxstrap est devenu Corestrap le 28 novembre 2026 et que le projet est en mode maintenance : issues et pull requests ne sont pas suivies.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Corestrap] --> B[Lanceur Roblox]
  A --> C[Interface WPF UI fork]
  A --> D[Signature SignPath]
  A --> E[Site et wiki]
```

## Essayer
Aucune commande n'est documentée : télécharger depuis corestrap.app ou les releases du dépôt.

## Coût et pièges
Gratuit. Windows uniquement (WPF). Le README met en garde contre les faux sites de téléchargement. Plus de 1 400 issues ouvertes et non traitées en maintenance. La bibliothèque d'interface est un fork ancien.

## Ce que ce n'est pas
Pas un outil officiel de Roblox, pas un outil de développement. Pas de développement actif annoncé.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer : utilitaire de jeu sans rapport avec data / IA / MLOps, et en maintenance seule.

