---
schema: 1
depot: NangoHQ/nango
source_readme_sha: 6b366925b5c3a58c
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer, clé d'API]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: surveiller
---

# NangoHQ/nango

> **Plateforme d'intégrations d'API et d'authentification pour agents IA et produits.**

## Le problème
Brancher un agent sur des dizaines d'API impose OAuth, renouvellement de jetons et gestion des limites.

## Ce que ça fait vraiment
Gère OAuth et clés pour plus de 1 000 API, relaie les requêtes avec reprises, et exécute des fonctions TypeScript (outils, synchronisations, webhooks). Compatible MCP et LangChain.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["packages/webapp"] --> SRV["packages/server"]
  SRV --> SHR["packages/shared"]
  SRV --> DB["packages/database"]
  DK["docker-compose.yaml"] --> SRV
  DOC["docs api-integrations"] --> SHR
```

## Essayer
Aucune commande shell dans le README : créer un compte, configurer une intégration, puis appeler le SDK `@nangohq/node`.

## Coût et pièges
Licence Elastic. L'auto-hébergement gratuit a des fonctions limitées ; le reste dépend du forfait.

## Ce que ce n'est pas
Pas un cadre d'agents ni un logiciel libre au sens usuel. Vos jetons clients transitent par ce service.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Intéressant si un agent doit agir sur les comptes SaaS de nombreux clients ; lire les limites de l'auto-hébergement avant.

