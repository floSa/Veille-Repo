---
schema: 1
depot: vpnhood/VpnHood
source_readme_sha: f9f0c78ebb2aad9e
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# vpnhood/VpnHood

> **VPN en C#**, client et serveur, conçu contre le filtrage réseau, pour particuliers et développeurs.

## Le problème
Des pare-feu avec inspection profonde bloquent les protocoles VPN courants.

## Ce que ça fait vraiment
Clients Windows, Android, iOS et Linux ; serveur Windows ou Linux sans droits administrateur ni configuration réseau.
Protocoles UDP, TCP, QUIC et camouflés, relais proxy, routage sélectif par application ou pays.
Bibliothèques NuGet et interface de facturation et de publicité pour créer sa propre application.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["VpnHood.slnx"] --> APP["src/apps"]
  APP --> LIB["src/libs"]
  TST["tests/VpnHood.Test"] --> LIB
  TAPP["AppLogic.Test"] --> APP
  PUB["pub/ Publish.ps1"] --> APP
  DOC["docs"] --> PUB
```

## Essayer
Aucune commande documentée dans le README ; les clients se téléchargent depuis la section « Get VpnHood » et la documentation détaille le reste.

## Coût et pièges
Code LGPL-2.1. Héberger ton serveur est à ta charge ; des intégrations publicitaires et de paiement existent pour les éditeurs.
Vérifier la légalité du contournement dans ton pays.

## Ce que ce n'est pas
Pas un anonymat garanti : un fournisseur peut tout de même bloquer (le README traite la question).
Le niveau gratuit de l'application publique n'est pas décrit ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À suivre si tu as besoin d'un tunnel auto-hébergé derrière un réseau restrictif ; l'audit de l'Open Tech Fund est un point favorable.

