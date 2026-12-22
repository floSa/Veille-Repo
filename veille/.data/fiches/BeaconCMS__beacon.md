---
schema: 1
depot: BeaconCMS/beacon
source_readme_sha: dc57990aaec2996c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# BeaconCMS/beacon

> **Un CMS intégré à Phoenix LiveView, pour équipes Elixir soucieuses de référencement.**

## Le problème
Les pages riches en contenu chargent lentement et pénalisent le référencement.

## Ce que ça fait vraiment
Stocke pages, layouts et composants en base.
Les compile à l'exécution et les sert par LiveView avec un cache de rendu.
Génère le CSS Tailwind, gère médias, GraphQL et métadonnées SEO.
L'administration est un projet séparé, beacon_live_admin.

## Comment c'est branché
```mermaid
flowchart TD
  C["lib/beacon/content.ex"] --> P["template/parser.ex"]
  P --> R["runtime_renderer.ex"]
  R --> K["page_render_cache.ex"]
  R --> L["web/live/page_live.ex"]
  RT["router.ex"] --> L
  CSS["runtime_css.ex"] --> L
```

## Essayer
```bash
mix archive.install hex phx_new && mix archive.install hex igniter_new
mix igniter.new my_app --install beacon,beacon_live_admin --with phx.new --beacon.site my_site
mix setup
mix phx.server
```

## Coût et pièges
Demande Elixir, Phoenix et une base de données.
Fonctions incomplètes et ruptures de compatibilité attendues avant la v1.0.

## Ce que ce n'est pas
Ce n'est pas un CMS clé en main hors Elixir.
Le constructeur visuel de pages en est à ses débuts.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : il faut un écosystème Elixir, et un CMS ne touche pas à tes sujets data.

