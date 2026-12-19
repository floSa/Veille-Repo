---
schema: 1
depot: trailhq/Trail-Code
source_readme_sha: 913c0588a7594fd9
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: adopter
---

# trailhq/Trail-Code

> Couche de contexte pour agents de code : carte du code et apprentissages d'équipe stockés dans le dépôt.

## Le problème
L'agent redécouvre le code à chaque session et peut défaire une décision que personne ne lui a transmise.

## Ce que ça fait vraiment
`trail init` analyse le dépôt avec tree-sitter (24 langages, sans modèle) en une carte de fichiers, fonctions et appelants, remise à jour à chaque changement. Les fichiers Markdown de `.trail/learnings/` conservent décisions, pistes écartées et pièges, partagés via git. `trail check` compare un changement aux apprentissages ; `trail team` résume la semaine. Câblage pour Claude Code, Cursor, Codex.

## Comment c'est branché
```mermaid
flowchart LR
  CODE["Dépôt de code"] --> MAP["graft/ carte tree-sitter"]
  MAP --> HK["Hooks et outils MCP"]
  HK --> AG["Agent de code"]
  AG --> LRN[".trail/learnings"]
  LRN --> CHK["trail check"]
```

## Essayer
```bash
npm install -g @trailhq/trail-code
trail init
trail note --title "<what it was about>"
trail check
trail team
```

## Coût et pièges
Node 22.3 ou plus. L'analyse des anciennes sessions utilise ton Claude Code, donc ton quota. Les mesures citées (46 % d'appels en moins, 33 sur 50 contre 27) viennent des auteurs. Télémétrie anonyme désactivable (`trail telemetry disable`).

## Ce que ce n'est pas
Pas un serveur : tout vit dans des fichiers, l'espace d'équipe est annoncé comme à venir. Il ne sauve un apprentissage que si tu le demandes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour un travail d'équipe avec des agents de code : MIT, fonctionne en local, apprentissages versionnés avec le code ; vérifie les gains sur ton propre dépôt.

