---
schema: 1
depot: software-mansion-labs/live-stash
source_readme_sha: 39e4bb4e8e559694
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

# software-mansion-labs/live-stash

> **Sauvegarde et restaure l'état d'une LiveView Phoenix après une reconnexion.**

## Le problème
Quand la connexion WebSocket tombe, les assigns côté serveur sont perdus.
L'utilisateur retrouve une page réinitialisée.

## Ce que ça fait vraiment
On déclare les clés à conserver, on appelle `stash/1`, puis `recover_state` au `mount`.
Stockage au choix : ETS par défaut, navigateur, Redis ou Mnesia.
Sauvegarde automatique en option.

## Comment c'est branché
```mermaid
flowchart TD
  API["lib/live_stash.ex"] --> OPT["opts_helpers.ex"]
  API --> AD["adapter.ex"]
  SUP["application.ex"] --> AD
  AD --> ETS["ETS"]
  AD --> BR["navigateur"]
  AD --> RM["Redis, Mnesia"]
  DEMO["examples/showcase_app"] --> API
```

## Essayer
Aucune commande shell documentée ; ajouter `{:live_stash, "~> 1.0"}` à `mix.exs` et initialiser le script dans `app.js`.

## Coût et pièges
Gratuit. Il faut Elixir et Phoenix, et Redis si tu choisis cet adaptateur.

## Ce que ce n'est pas
Ce n'est pas fait pour les formulaires, les bascules d'interface ni l'état d'URL.
Le README indique de meilleures options pour ces cas.

## Alternatives
Aucun dépôt nommé ; le README renvoie aux mécanismes natifs de LiveView.

## Pour toi
À ignorer hors projet Phoenix : besoin propre à l'écosystème Elixir.

