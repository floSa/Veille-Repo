---
schema: 1
depot: sigstore/protobuf-specs
source_readme_sha: 558826239f106885
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# sigstore/protobuf-specs

> **Définitions protobuf** des messages Sigstore et code généré, pour auteurs de clients.

## Le problème
Des clients en plusieurs langages doivent sérialiser les mêmes messages de signature.

## Ce que ça fait vraiment
Décrit bundle, trustroot et Rekor.
`make all` lance des conteneurs qui régénèrent les bindings Go et Python ; `gen/` contient aussi Ruby, Rust et TypeScript.

## Comment c'est branché
```mermaid
flowchart TD
  P["protos"] --> M["Makefile"]
  S["service-protos/rekor/v2"] --> M
  M --> B["protoc-builder"]
  B --> G["gen/pb-go"]
  B --> Y["gen/pb-python"]
  P --> J["java"]
```

## Essayer
```bash
make all
```

## Coût et pièges
Docker en utilisateur non root pour régénérer. Les schémas JSON ont été retirés en 2025.

## Ce que ce n'est pas
Pas un outil de signature : pour signer, il faut un client Sigstore.
Le conteneur « service builder » n'est pas supporté pour des tiers.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu signes des modèles ou artefacts avec Sigstore ; on consomme les bindings via un client plutôt qu'en direct.

