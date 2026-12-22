---
schema: 1
depot: capnproto/capnproto
source_readme_sha: 5e5b26a01ad40256
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# capnproto/capnproto

> **Format binaire d'échange de données et RPC à capacités, principalement en C++.**

## Le problème
Encoder et décoder des messages JSON ou Protobuf coûte du temps à haut débit.

## Ce que ça fait vraiment
La bibliothèque KJ fournit asynchrone, entrées-sorties et HTTP. Au-dessus, la sérialisation capnp, un compilateur de fichiers `.capnp` vers C++ et un RPC par capacités.

## Comment c'est branché
```mermaid
flowchart TD
  P["parser.c++"] --> CG["capnpc-c++.c++"]
  CG --> MSG["message.c++"]
  LAY["layout.c++"] --> MSG
  MSG --> SER["serialize.c++"]
  ASY["kj/async.c++"] --> RPC["rpc.c++"]
  RPC --> TP["rpc-twoparty.c++"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. La branche présentée est celle de la v2, avec ruptures d'API possibles ; la stable est `master`.

## Ce que ce n'est pas
Pas un format lisible à l'oeil. La comparaison de vitesse du README est une boutade, pas une mesure.

## Alternatives
Protocol Buffers est cité comme comparaison, sans lien de dépôt.

## Pour toi
À envisager seulement pour une liaison C++ à très faible latence ; sinon les formats usuels sont mieux outillés.

