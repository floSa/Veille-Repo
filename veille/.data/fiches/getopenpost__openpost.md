---
schema: 1
depot: getopenpost/openpost
source_readme_sha: 1efad30717044f98
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# getopenpost/openpost

> Planificateur de publications sociales open source avec éditeurs d'image et de vidéo intégrés, pour créateurs et équipes.

## Le problème
Planifier des publications demande plusieurs outils séparés (Buffer, CapCut, Photoshop, Bitly), chacun avec son abonnement.

## Ce que ça fait vraiment
Rédige un fil ou un post une fois, l'adapte par réseau, le planifie sur un calendrier ou des files d'attente. Éditeurs d'image et de vidéo dans le navigateur, bibliothèque de médias, liens suivis avec QR codes, messagerie, analytique. Workflows visuels (releases GitHub, RSS), API REST, SDK TypeScript, CLI, MCP et n8n.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Interface web] --> B[OpenPost]
  B --> C[(PostgreSQL)]
  B --> D[Stockage média local]
  B --> E[Réseaux sociaux / Zernio]
  F[API / SDK / CLI / MCP] --> B
```

## Essayer
Le README renvoie à la documentation pour l'auto-hébergement : Docker Compose lance un conteneur avec PostgreSQL et stockage local. Aucune commande n'y figure.

## Coût et pièges
Hébergé : essai de 14 jours avec carte bancaire, ou liste d'attente. Auto-hébergé : gratuit, PostgreSQL 17 possible en externe. Zernio est un service tiers (lien d'affiliation). Les connexions aux réseaux demandent des applications développeur ou une clé Zernio.

## Ce que ce n'est pas
Pas un outil d'analyse de données : l'IA ne sert qu'à rédiger des idées. Les fonctions d'IA demandent une configuration à part. La migration depuis la v7 nécessite une procédure.

## Alternatives
- Buffer : outil que remplace OpenPost, cité dans le README.

## Pour toi
À ignorer : outil marketing sans lien avec la data ou le MLOps, hors son serveur MCP.

