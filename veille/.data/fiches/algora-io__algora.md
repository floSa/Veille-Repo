---
schema: 1
depot: algora-io/algora
source_readme_sha: f87991b0421f9721
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [Docker, service tiers, Node]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# algora-io/algora

> **Plateforme de primes et d'embauche** open source, pour entreprises et développeurs contributeurs.

## Le problème
Récompenser des contributeurs externes demande de gérer primes, paiements et conformité. Recruter sur leurs contributions est manuel.

## Ce que ça fait vraiment
Application web pour publier offres, contrats et primes. Application GitHub qui crée primes et pourboires sur les issues et PR. Traitement des paiements et de la conformité. Auto-hébergeable, ou utilisable sur Algora.io.

## Comment c'est branché
```mermaid
flowchart TD
  B["Navigateur"] --> EP["lib/algora_web endpoint.ex"]
  EP --> UI["Controllers et LiveViews"]
  UI --> DOM["lib/algora contextes"]
  DOM --> DB["Postgres via repo.ex"]
  DOM --> GH["integrations/github client.ex"]
  DOM --> PSP["lib/algora/psp Stripe"]
```

## Essayer
```sh
git clone git@github.com:algora-io/algora.git && cd algora
cp .env.example .env && direnv allow .env
make postgres
make install
make server
```

## Coût et pièges
Il faut Docker, Elixir, Erlang et Node.js. L'usage complet demande une application GitHub, un compte Stripe, un stockage S3 et un tunnel pour les webhooks. L'AGPL-3.0 oblige à publier les modifications d'un service exposé.

## Ce que ce n'est pas
Pas un simple bot de primes : c'est une application complète avec paiements. Les fonctions de matching et de tri automatique des candidats sont décrites pour Algora.io hébergé, pas garanties en auto-hébergement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer comme outil de travail : la pile Elixir et la place de marché ne servent pas un projet data, sauf si vous cherchez des primes en tant que contributeur.

