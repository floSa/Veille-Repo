---
schema: 1
depot: francoismichel/ssh3
source_readme_sha: ce67845ca6ae2169
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# francoismichel/ssh3

> **Shell distant** expérimental sur HTTP/3, issu de la recherche, avec authentification par OpenID Connect.

## Le problème
L'ouverture d'une session SSH demande plusieurs allers-retours, et un serveur exposé est vite repéré par les balayages.

## Ce que ça fait vraiment
Utilise QUIC et TLS 1.3, avec trois allers-retours à l'ouverture au lieu de 5 à 7.
Authentifie par mot de passe, clé publique ou OpenID Connect.
Redirige TCP et UDP, gère le proxy jump et l'agent SSH.
Cache le serveur derrière une URL secrète.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cmd/ssh3/main.go"] --> CL["client/client.go"]
  CL --> SRV["server.go"]
  SRV --> AUTH["server_auth/handlers.go"]
  AUTH --> OIDC["openid_connect.go"]
  SRV --> CONV["conversation.go"]
  CONV --> CHAN["channel.go"]
```

## Essayer
```bash
go install github.com/francoismichel/ssh3/cmd/...@latest
```

## Coût et pièges
Il faut un certificat X.509, et les droits root pour ouvrir des sessions d'autres utilisateurs. Aucun démon n'est fourni. Les auteurs déconseillent la production et le nom doit changer. Dernier push en septembre 2024.

## Ce que ce n'est pas
Ce n'est pas un remplaçant validé d'OpenSSH : aucune revue cryptographique approfondie. Plus rapide à la connexion, pas en débit.

## Alternatives
Aucun dépôt nommé avec son chemin dans le README, qui compare à OpenSSH.

## Pour toi
À ignorer pour l'instant : non audité et peu actif, donc impropre à l'accès à des serveurs de calcul.

