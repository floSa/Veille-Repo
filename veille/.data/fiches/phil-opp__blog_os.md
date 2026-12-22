---
schema: 1
depot: phil-opp/blog_os
source_readme_sha: 70202e1d32b25749
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# phil-opp/blog_os

> **Série de tutoriels** pour écrire un système d'exploitation en Rust, destinée aux curieux du bas niveau.

## Le problème
Apprendre le fonctionnement d'un noyau sans guide progressif est très ardu.

## Ce que ça fait vraiment
Le dépôt contient les sources du blog : articles sur noyau minimal, interruptions, pagination, tas et async/await.
Le code de chaque article vit sur sa propre branche `post-XX`.
Une première édition, abandonnée, reste consultable.

## Comment c'est branché
```mermaid
flowchart TD
  E2["blog/content/edition-2/posts"] --> TP["blog/templates"]
  E1["blog/content/edition-1/posts"] --> TP
  CF["blog/config.toml"] --> TP
  BB["blog/before_build.py"] --> CF
  DK["docker/Dockerfile"] --> EN["docker/entrypoint.sh"]
```

## Essayer
```bash
git worktree add code post-10
```

## Coût et pièges
Gratuit. Les instructions de compilation sont dans le README de chaque branche. Il faut connaître un peu Rust.

## Ce que ce n'est pas
Pas un système d'exploitation utilisable.
La branche principale ne contient pas le code des articles.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data et l'IA, car c'est de la formation système ; à lire par curiosité si tu veux apprendre Rust en profondeur.

