---
schema: 1
depot: sasa1977/elixir-in-action
source_readme_sha: eedf5084a328beca
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# sasa1977/elixir-in-action

> **Code** d'accompagnement du livre Elixir in Action, troisième édition, pour ses lecteurs.

## Le problème
Recopier les exemples d'un livre à la main est lent et source d'erreurs.
Le dépôt les fournit prêts à compiler.

## Ce que ça fait vraiment
Un dossier par chapitre, d'une liste de tâches simple jusqu'à une application complète.
La progression va des fonctions pures aux processus, à la supervision, au serveur web et à une release Docker.
Un fichier `.tool-versions` fige les versions d'Elixir et Erlang.

## Comment c'est branché
```mermaid
flowchart TD
  C4["ch04 todo_crud.ex"] --> C5["ch05 todo_server.ex"]
  C5 --> C6["ch06 server_process.ex"]
  C6 --> C7["ch07 lib/todo/cache.ex"]
  C7 --> C8["ch08 system.ex"]
  C8 --> C11["ch11 lib/todo/web.ex"]
  C11 --> C13["ch13 Dockerfile"]
```

## Essayer
```bash
asdf install
```

## Coût et pièges
Gratuit, mais Elixir 1.15, Erlang 26.x et git sont requis. Sans le livre, les explications manquent.

## Ce que ce n'est pas
Ce n'est pas le livre ni une bibliothèque à intégrer.
Aucune licence déclarée : la réutilisation du code n'est pas autorisée par défaut.

## Alternatives
Non documenté (les éditions précédentes sont seulement mentionnées).

## Pour toi
À ignorer sauf si tu lis le livre : le code n'a de valeur qu'avec lui et Elixir reste hors de la pile data usuelle.

