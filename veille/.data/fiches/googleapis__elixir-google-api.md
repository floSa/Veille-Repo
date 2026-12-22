---
schema: 1
depot: googleapis/elixir-google-api
source_readme_sha: efe922c3f608f789
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [archivé, dépend d'un SaaS]
verdict: ignorer
---

# googleapis/elixir-google-api

> Clients Elixir générés pour les API Google, dépôt désormais archivé et non maintenu.

## Le problème
Appeler les API Google depuis Elixir demande sinon d'écrire requêtes, modèles et authentification à la main.

## Ce que ça fait vraiment
Il contient un client par API sous `clients/` et le générateur : des tâches mix téléchargent les descriptions discovery, les convertissent en OpenAPI puis produisent le code. L'authentification passe par le paquet goth. Les clients générés sont annoncés expérimentaux.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config/apis.json"] --> MIX["lib/mix"]
  MIX --> SPEC["specifications/gdd"]
  SPEC --> GEN["lib/google_apis"]
  TPL["template/elixir"] --> GEN
  GEN --> CLI["clients/"]
  TEST["test/google_apis_test.exs"] --> GEN
```

## Essayer
```bash
mix deps.get
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service_account.json
```

## Coût et pièges
Code gratuit ; les appels sont facturés par Google selon l'API. Il faut Elixir et un compte Google Cloud. La génération demande aussi Node et Docker.

## Ce que ce n'est pas
Ce n'est pas un produit Google officiellement pris en charge. Aucun correctif à attendre : le code est livré en l'état.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : archivé, et dans un contexte data tu passerais plutôt par les clients officiels d'un autre langage.

