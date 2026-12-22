---
schema: 1
depot: hyperledger-identus/cloud-agent
source_readme_sha: 1bb96579680f6598
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# hyperledger-identus/cloud-agent

> **Agent d'identité décentralisée** côté serveur, pour émettre et vérifier des attestations vérifiables.

## Le problème
Les protocoles d'identité auto-souveraine demandent cryptographie et échanges entre agents complexes.

## Ce que ça fait vraiment
API REST pour émettre, détenir et vérifier des attestations JWT-VC, SD-JWT-VC et AnonCreds (le README dit « à venir » pour ce dernier en introduction).
DIDComm V2, méthodes `did:prism` et `did:peer`, multi-location, webhooks.
Cardano comme registre, Vault pour les secrets.
Un contrôleur métier, dans le langage de son choix, pilote l'agent en HTTP.

## Comment c'est branché
```mermaid
flowchart TD
E["Contrôleur métier"] --> CA["Cloud Agent"]
CA --> CASTOR["castor"]
CA --> POLLUX["pollux"]
CA --> CONNECT["connect"]
CA --> VAULT["Vault"]
CA --> PRISM["PRISM Node"]
CA --> EVENT["event-notification"]
```

## Essayer
```bash
sbt clean compile test docker:publishLocal
curl http://localhost:8080/cloud-agent/_system/health
```

## Coût et pièges
Java 21 et sbt pour compiler ; au moins 2 Go de RAM en configuration de développement.
Les versions d'agent et de PRISM Node doivent correspondre, selon le tableau du README.

## Ce que ce n'est pas
Pas un portefeuille mobile.
La configuration de développement ne persiste pas les DID.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer tant qu'aucun besoin d'identité vérifiable n'existe, car la pile à exploiter est lourde.

