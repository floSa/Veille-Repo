---
schema: 1
depot: ErlichLiu/Proma
source_readme_sha: 485a934ba006fcf8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# ErlichLiu/Proma

> **Application de bureau pour agents IA, avec projets, mémoire, skills et MCP.**

## Le problème
Les agents en terminal montrent peu ce qu'ils font et mélangent les contextes. Explorer une piste annexe pollue la conversation principale.

## Ce que ça fait vraiment
Modes chat, agent et plan, avec sous-sessions, explorations parallèles rapportables dans la session principale, tâches planifiées, terminal et navigateur intégrés. Mémoire par projet (`AGENTS.md`, `MEMORY.md`). Diffs par tour et gestion des worktrees. Aperçu de Markdown, PDF et documents Office.

## Comment c'est branché
```mermaid
flowchart TD
  EL["apps/electron"] --> UI["packages/ui"]
  EL --> CORE["packages/core"]
  EL --> SESS["packages/session-core"]
  CLI["apps/cli"] --> CORE
  CORE --> SHA["packages/shared"]
  SESS --> SHA
  PAT["patches/"] --> EL
```

## Essayer
Aucune commande d'installation dans le README : télécharger l'installeur depuis GitHub Releases (macOS, Windows, `.deb` ou AppImage). Pour contribuer, les scripts se lancent avec Bun.

## Coût et pièges
En version libre, tu fournis tes clés et paies tes fournisseurs. L'auteur annonce ralentir cette version au profit de l'offre commerciale.

## Ce que ce n'est pas
Pas un modèle ni un service d'inférence. AGPL-3.0 oblige à publier les modifications d'un service exposé, et contribuer autorise une relicence commerciale. Documentation principalement en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour les idées de gestion du contexte d'agent, mais le rythme réduit de la version libre déconseille d'en dépendre.

