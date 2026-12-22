---
schema: 1
depot: bufbuild/buf
source_readme_sha: 5e53ec11f41c0377
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# bufbuild/buf

> **Chaîne d'outils Protobuf** qui remplace protoc et ses scripts, pour les équipes d'API.

## Le problème
Des appels `protoc -I` bricolés se désynchronisent, et une rupture de schéma se découvre quand les clients cassent.

## Ce que ça fait vraiment
Compile, formate et lint les fichiers `.proto` avec son propre compilateur.
`buf breaking` compare le schéma à une branche, une archive ou un module du registre.
`buf generate` pilote les plugins depuis `buf.gen.yaml`, en local ou à distance.
`buf push` publie vers le Buf Schema Registry.

## Comment c'est branché
```mermaid
flowchart TD
  cmd["cmd/buf"] --> logic["private/buf"]
  lint["cmd/protoc-gen-buf-lint"] --> logic
  yaml["buf.yaml"] --> pkg["private/bufpkg"]
  logic --> pkg
  proto["proto/buf"] --> gen["private/gen"]
  pkg --> gen
```

## Essayer
```bash
brew install bufbuild/buf/buf
buf config init
buf build
buf lint
buf breaking --against '.git#branch=main'
buf generate
```

## Coût et pièges
Le cœur du CLI marche sans compte. Plugins distants, SDK générés et contrôles côté serveur passent par le registre et un compte.
Les commandes sous `buf beta` peuvent changer sans préavis.

## Ce que ce n'est pas
Pas un framework RPC : pour cela le README renvoie à ConnectRPC.
Utile seulement si l'on écrit déjà des schémas Protobuf.

## Alternatives
Le README ne nomme que `protoc`, sans dépôt : le garder suffit pour un seul fichier sans contrôle de compatibilité.

## Pour toi
À surveiller : intéressant dès qu'un service de modèles expose du gRPC, car le contrôle de ruptures en CI évite de casser les clients ; inutile en REST pur.

