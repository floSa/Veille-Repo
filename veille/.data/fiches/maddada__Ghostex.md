---
schema: 1
depot: maddada/Ghostex
source_readme_sha: a6a7fe1606c004af
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# maddada/Ghostex

> **Espace de travail** multiplateforme pour piloter plusieurs agents de code depuis une seule application.

## Le problème
Des agents lancés dans des terminaux séparés se perdent, et il est difficile de les suivre à distance.

## Ce que ça fait vraiment
Vues chat et terminal, changement d'agent à la volée et agents qui en pilotent d'autres.
IDE VS Code optionnel, navigateur Chromium, worktrees, automatisations planifiées et recherche des sessions.
Machines distantes par code ou SSH, applications mobiles, suivi des limites Claude et Codex.

## Comment c'est branché
```mermaid
flowchart TD
  D["apps/desktop"] --> CH["gx-chat-core"]
  D --> CO["gx-core"]
  D --> G[".dependencies/ghostty"]
  D --> S["server/src"]
  M["apps/mobile"] --> PR["server/push-relay"]
  S --> COL["server/collab"]
  S --> SH["server/share-relay"]
```

## Essayer
```bash
brew install ghostex
yay -S ghostex-bin
```
Windows : `irm https://ghostex.dev/install.ps1 | iex`.

## Coût et pièges
Les abonnements aux agents restent à ta charge. L'installation Windows par script contourne l'avertissement SmartScreen : à lire avant de lancer. La version iOS passe par Discord.

## Ce que ce n'est pas
Pas un agent ni un modèle : il orchestre ceux que tu as. Le tableau comparatif est celui de l'auteur.

## Alternatives
- cmux : cité comme comparaison, macOS seulement d'après le tableau.

## Pour toi
À essayer si tu fais tourner plusieurs agents en parallèle, surtout sous Linux ; surveiller la solidité d'un projet à un seul mainteneur.

