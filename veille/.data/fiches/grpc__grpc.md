---
schema: 1
depot: grpc/grpc
source_readme_sha: 15823e28dd6dcadf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: adopter
---

# grpc/grpc

> **Un framework d'appel de procédure distante multilangage, pour relier des services.**

## Le problème
Des API maison entre services et langages demandent sérialisation, contrats et gestion des flux à la main.

## Ce que ça fait vraiment
Un client appelle un service enregistré sur un serveur via un canal et reçoit statut et réponse.
Le dépôt contient le cœur C++ partagé et les liaisons C++, Python, Ruby, PHP, C# et Objective-C.
Le moteur EventEngine gère les connexions ; la sécurité et l'autorisation s'ajoutent au-dessus.

## Comment c'est branché
```mermaid
flowchart TD
  C["channel.h"] --> CC["create_channel.h"]
  CC --> EE["event_engine.h"]
  EE --> P["posix_engine.cc"]
  SB["server_builder.h"] --> S["server.h"]
  S --> H["method_handler.h"]
  S --> Q["completion_queue.h"]
```

## Essayer
```bash
pip install grpcio
npm install @grpc/grpc-js
```

## Coût et pièges
Gratuit. Compiler le cœur depuis les sources est lourd ; en Python, le paquet suffit.
Java, Go, Node et .NET ont des dépôts séparés.

## Ce que ce n'est pas
Pas une API REST directement utilisable par un navigateur : le web passe par grpc-web.
Ni un bus de messages ni un maillage de services.

## Alternatives
- grpc-go : implémentation Go, dans son propre dépôt.
- grpc-java : implémentation Java.
- grpc-web : pour les clients navigateur.

## Pour toi
À adopter : c'est une brique courante du service de modèles et des échanges entre microservices, qu'il vaut mieux savoir lire.

