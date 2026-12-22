---
schema: 1
depot: naymspace/backpex
source_readme_sha: ee530a300e299ad3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# naymspace/backpex

> **Panneaux d'administration Phoenix LiveView** générés à partir de schémas Ecto, pour développeurs Elixir.

## Le problème
Écrire à la main listes, formulaires, filtres et droits d'un back-office est répétitif.

## Ce que ça fait vraiment
Un module LiveResource déclare champs, filtres, actions et autorisations.
Il produit les vues de liste, de détail et d'édition avec recherche, métriques et mises à jour en direct.
Un plugin Claude Code et des règles d'usage aident les agents.

## Comment c'est branché
```mermaid
flowchart TD
  RT["router.ex"] --> LR["live_resource.ex"]
  LR --> LRI["live_resource/index.ex"]
  LR --> AUTH["authorization.ex"]
  LRI --> ADP["adapters/ecto.ex"]
  LRI --> HTML["html/resource.ex"]
  DPL["post_live.ex"] --> LR
```

## Essayer
```bash
mix archive.install hex igniter_new
mix igniter.install backpex
```

## Coût et pièges
Gratuit, MIT. Elixir 1.16, Phoenix 1.7 ou 1.8, Tailwind 4 ; une seule clé primaire par schéma.
L'installeur modifie le projet : relire le diff.

## Ce que ce n'est pas
Ce n'est pas un service séparé.
Il ne sert à rien hors d'une application Phoenix.

## Alternatives
- ash_backpex : pont communautaire pour brancher Backpex à des ressources Ash.

## Pour toi
À ignorer, car ta pile est très probablement en Python et cet outil exige Elixir.

