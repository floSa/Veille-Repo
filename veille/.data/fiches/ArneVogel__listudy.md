---
schema: 1
depot: ArneVogel/listudy
source_readme_sha: c40af791f9724ce8
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# ArneVogel/listudy

> **Application web d'entraînement aux échecs, écrite en Elixir avec Phoenix.**

## Le problème
Mémoriser des ouvertures et travailler la tactique demande un outil d'entraînement dédié.

## Ce que ça fait vraiment
Site Phoenix adossé à PostgreSQL, avec études PGN, exercices à l'aveugle et traductions gettext. Un script Python génère des images d'ouvertures (facultatif).

## Comment c'est branché
```mermaid
flowchart TD
  CF["config/config.exs"] --> EP["endpoint.ex"]
  EP --> RT["router.ex"]
  RT --> BT["blind_tactics.ex"]
  RT --> AU["authors.ex"]
  APP["application.ex"] --> SD["priv/repo/seeds.exs"]
  GT["gettext.ex"] --> PO["priv/gettext"]
  PR["scripts/prod"] --> EP
```

## Essayer
```bash
mix setup
npm install --prefix assets
mkdir priv/static/study_pgn
mkdir priv/static/images/opening
mix ecto.create
mix ecto.migrate
mix run priv/repo/seeds.exs
mix phx.server
```

## Coût et pièges
Elixir, npm et PostgreSQL requis. L'utilisateur et le mot de passe de base attendus sont `postgres` : à changer hors développement local.

## Ce que ce n'est pas
Ce n'est pas un moteur d'échecs ni un paquet clé en main : le README vise surtout les contributeurs et traducteurs.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu joues aux échecs : aucun apport data ou IA.

