---
schema: 1
depot: DefiLlama/chainlist
source_readme_sha: 9c2bd3433817a517
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# DefiLlama/chainlist

> Annuaire de réseaux blockchain et de points d'accès RPC, pour utilisateurs de portefeuilles.

## Le problème
Ajouter un réseau à un portefeuille demande de chercher identifiants et adresses RPC fiables.

## Ce que ça fait vraiment
Il liste les chaînes et leurs RPC sur un site Next.js qui les ajoute au portefeuille.
Les données viennent de fichiers du dossier constants.
Les ajouts passent par pull request et un fichier JSON expose l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  add["additionalChainRegistry"] --> gen["generate-json.js"]
  rpc["extraRpcs.js"] --> gen
  gen --> idx["pages/index.js"]
  idx --> list["components/RPCList"]
  list --> hook["useAddToNetwork.jsx"]
```

## Essayer
Aucune commande documentée : les données sont sur https://chainlist.org/rpcs.json.

## Coût et pièges
Gratuit ; les RPC listés sont fournis par des tiers, à évaluer avant d'y envoyer des transactions.

## Ce que ce n'est pas
Pas un fournisseur RPC ni une garantie de fiabilité des adresses.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf analyse de données on-chain, où le fichier JSON peut servir de référentiel de chaînes.

