---
schema: 1
depot: wintermeyer/vutuv
source_readme_sha: a0612813178560de
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# wintermeyer/vutuv

> **Réseau social professionnel** fédéré et auto-hébergeable, pour particuliers, organisations et intranets.

## Le problème
Les réseaux professionnels propriétaires enferment profils et contacts.
Une organisation ne peut pas héberger le sien.

## Ce que ça fait vraiment
Profils, publications, messages directs, pages d'organisation vérifiées par domaine et offres d'emploi.
Fédère en ActivityPub sur activation par membre.
Connexion sans mot de passe, sorties Markdown et JSON, API REST OAuth 2.
Modération d'images par un modèle de vision Ollama local, désactivable.

## Comment c'est branché
```mermaid
flowchart TD
  web["lib/vutuv_web"] --> ctx["lib/vutuv"]
  ctx --> repo["priv/repo"]
  web --> gt["priv/gettext"]
  cfg["config/runtime.exs"] --> ctx
  dep["scripts/deploy.sh"] --> rel["rel/env.sh.eex"]
  rel --> sysd["scripts/systemd"]
```

## Essayer
```bash
mise install
mix setup
mix phx.server
```

## Coût et pièges
Besoin d'Elixir, Erlang, Node et PostgreSQL ; nginx et SMTP pour la production, voir `docs/ADMINS.md`.
La modération d'images demande Ollama.

## Ce que ce n'est pas
Pas un réseau avec l'audience de LinkedIn.
La portée réelle dans le Fediverse ne peut pas être mesurée, selon le README lui-même.

## Alternatives
- Mastodon : cité comme réseau fédéré pouvant suivre les membres.

## Pour toi
Surveiller : la modération par modèle local et la documentation d'architecture sont des cas concrets à étudier, le produit lui-même est hors sujet.

