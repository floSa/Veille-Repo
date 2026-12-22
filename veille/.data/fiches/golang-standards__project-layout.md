---
schema: 1
depot: golang-standards/project-layout
source_readme_sha: 521f05a1955ae80c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# golang-standards/project-layout

> **Une proposition d'arborescence de dossiers pour les applications Go de taille importante.**

## Le problème
Sans convention, un projet Go qui grossit accumule dépendances cachées et code mal rangé.
Chaque équipe réinvente son organisation.

## Ce que ça fait vraiment
Le dépôt décrit des dossiers usuels : `/cmd`, `/internal`, `/pkg`, `/api`, `/configs`, `/build`, `/deployments`, `/test`, `/docs`.
Il explique leur rôle et ce qu'il vaut mieux éviter, comme `/src`.
On le clone, on garde l'utile et on supprime le reste.

## Comment c'est branché
```mermaid
flowchart TD
  CMD["/cmd"] --> APP["/internal/app"]
  APP --> IPKG["/internal/pkg"]
  APP --> PKG["/pkg"]
  API["/api"] --> APP
  CONF["/configs"] --> CMD
  BUILD["/build"] --> DEP["/deployments"]
```

## Essayer
Aucune commande d'installation documentée ; le README conseille de commencer par formater et analyser son code avec `gofmt` et `staticcheck`.

## Coût et pièges
Gratuit. Le README juge lui-même cette structure excessive pour un apprentissage ou un prototype.

## Ce que ce n'est pas
Ce n'est pas un standard officiel de l'équipe Go.
Ni un framework ni un guide d'architecture : il ne traite pas, par exemple, la Clean Architecture.

## Alternatives
- La page « Organizing a Go module » de la documentation officielle, citée par le README, est à préférer pour débuter.

## Pour toi
À ignorer tant que tu n'écris pas de services en Go ; même alors, part de la documentation officielle et d'un seul `main.go`.

