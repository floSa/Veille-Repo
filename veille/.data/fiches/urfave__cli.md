---
schema: 1
depot: urfave/cli
source_readme_sha: ad4210b32b827134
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

# urfave/cli

> **Bibliothèque Go déclarative** pour construire des outils en ligne de commande avec sous-commandes et drapeaux.

## Le problème
Analyser arguments, aide et complétion à la main en Go produit du code répétitif.

## Ce que ça fait vraiment
Elle gère commandes et sous-commandes avec alias, drapeaux typés, drapeaux courts combinés et aide flexible.
Elle propose la complétion pour bash, zsh, fish et PowerShell, sans dépendance hors bibliothèque standard.
Les valeurs peuvent venir de variables d'environnement, de fichiers ou d'un module pour formats structurés.

## Comment c'est branché
```mermaid
flowchart TD
  C["command.go"] --> S["command_setup.go"]
  S --> P["command_parse.go"]
  P --> F["flag.go"]
  F --> V["value_source.go"]
  P --> R["command_run.go"]
  R --> H["help.go"]
  C --> Co["completion.go"]
```

## Essayer
Aucune commande documentée dans le README : voir le site de documentation, construit depuis `./docs`.

## Coût et pièges
Gratuit sous MIT. Nécessite la chaîne Go.
La documentation man et Markdown passe par le module séparé `urfave/cli-docs`.

## Ce que ce n'est pas
Pas un outil prêt à l'emploi ni un cadre d'application complet.
La lecture de fichiers YAML ou JSON demande `urfave/cli-altsrc`.

## Alternatives
non documenté

## Pour toi
À surveiller : pertinent seulement si tu écris des outils d'infrastructure en Go ; en Python le besoin se règle ailleurs.

