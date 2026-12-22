---
schema: 1
depot: ElementsProject/lightning
source_readme_sha: 56e56d0548a58ee5
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# ElementsProject/lightning

> **Implémentation en C** du protocole Lightning Network, pour opérer son propre nœud Bitcoin.

## Le problème
Payer en bitcoin sur la chaîne principale est lent à confirmer pour de petits montants.
Il faut un nœud Lightning conforme à la spécification pour ouvrir des canaux et payer hors chaîne.

## Ce que ça fait vraiment
Le démon `lightningd` gère canaux, fonds et factures à côté d'un `bitcoind` synchronisé.
Il expose un JSON-RPC 2.0 sur socket Unix, utilisé par `lightning-cli` ou un client Python.
Des plugins ajoutent des fonctions ; `msggen` génère clients et schémas depuis `doc/schemas`.
En production sur le réseau principal depuis 2018, selon le README.

## Comment c'est branché
```mermaid
flowchart TD
  LD["lightningd"] --> CD["connectd"]
  LD --> WA["wallet"]
  LD --> BT["bitcoin"]
  LD --> CO["common"]
  CD --> WI["wire"]
  LD --> PL["plugins"]
  MG["contrib msggen"] --> PY["contrib pyln-client"]
  PY --> LD
```

## Essayer
```bash
. contrib/startup_regtest.sh
lightningd --network=bitcoin --log-level=debug
lightning-cli newaddr
lightning-cli listfunds
```

## Coût et pièges
Linux ou macOS, et un `bitcoind` 25.0 ou plus entièrement synchronisé. Des bitcoins réels sont engagés dans les canaux.
Un `bitcoind` élagué qui supprime des blocs non lus bloque le nœud ; perdre le mot de passe du `hsm_secret` chiffré, c'est perdre les fonds.

## Ce que ce n'est pas
Pas un portefeuille grand public ni un service hébergé.
Chiffrer le `hsm_secret` ne verrouille pas les fonds pendant que le démon tourne.

## Alternatives
Aucun projet concurrent nommé dans le README.

## Pour toi
Ignorer pour un profil data / IA / MLOps : c'est une infrastructure de paiement Bitcoin, utile seulement si tu opères un nœud.

