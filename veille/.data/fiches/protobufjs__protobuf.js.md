---
schema: 1
depot: protobufjs/protobuf.js
source_readme_sha: 26e83fc3018a9044
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# protobufjs/protobuf.js

> **Implémentation JavaScript de Protocol Buffers**, pour Node et navigateurs, sans dépendre de protoc.

## Le problème
Échanger du Protobuf en JavaScript avec la chaîne officielle impose protoc et une étape de génération.

## Ce que ça fait vraiment
Charge des `.proto` par réflexion, puis génère à l'exécution encodeurs, décodeurs et convertisseurs.
La CLI `pbjs` produit du code statique ou des bundles avec déclarations TypeScript.
Services indépendants du transport, ProtoJSON et format texte en extensions.

## Comment c'est branché
```mermaid
flowchart TD
  PARSE["src/parse.js"] --> ROOT["src/root.js"]
  ROOT --> GEN["encoder.js, decoder.js"]
  GEN --> IO["reader.js et writer.js"]
  PBJS["cli/pbjs.js"] --> PARSE
  PBJS --> TGT["static-module.js"]
```

## Essayer
```bash
npm install protobufjs
npm install --save-dev protobufjs-cli
npx pbjs -t static-module -w esm -o awesome.js --dts awesome.proto
```

## Coût et pièges
`encode` ne valide pas l'entrée : utiliser `verify` ou `fromObject`.
Les champs inconnus sont jetés par défaut ; borner la taille des entrées non fiables. Épingler la version du CDN.

## Ce que ce n'est pas
Ce n'est pas un serveur RPC : il faut brancher soi-même HTTP ou gRPC.
Les chiffres de performance sont ceux du projet, à reproduire chez soi.

## Alternatives
Le README compare à protoc-gen-js et protoc-gen-es, sans nommer leurs dépôts.

## Pour toi
À surveiller : pertinent si un service Node consomme des messages Protobuf, par exemple ceux d'un serveur de modèles ; inutile en Python.

