---
schema: 1
depot: kivra/oauth2_client
source_readme_sha: 60836644775507c3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# kivra/oauth2_client

> **Client OAuth2 en Erlang** pour consommer des API REST protégées.

## Le problème
Obtenir un jeton et se réauthentifier quand il expire est répétitif et source d'erreurs.

## Ce que ça fait vraiment
Implémente les flux Client Credentials et mot de passe, avec une variante Azure AD. Il enveloppe restclient, rejoue les requêtes après renouvellement du jeton et garde un cache de jetons supervisé par OTP.

## Comment c'est branché
```mermaid
flowchart TD
  APP["oauth2c_app.erl"] --> SUP["oauth2c_sup.erl"]
  SUP --> CACHE["oauth2c_token_cache.erl"]
  CORE["oauth2c.erl"] --> CACHE
  HRL["include/oauth2c.hrl"] --> CORE
  TEST["oauth2c_SUITE.erl"] --> CORE
```

## Essayer
Aucune commande shell documentée ; appel depuis le shell Erlang :
```erlang
oauth2c:retrieve_access_token(<<"client_credentials">>, <<"Url">>, <<"Client">>, <<"Secret">>).
```

## Coût et pièges
Gratuit ; il faut un projet Erlang (build rebar) et un serveur OAuth2 auquel se connecter.

## Ce que ce n'est pas
Ce n'est pas un serveur d'autorisation, et les flux avec redirection utilisateur (code d'autorisation) ne sont pas cités.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors écosystème Erlang : en Python, les clients OAuth2 habituels couvrent ce besoin.

