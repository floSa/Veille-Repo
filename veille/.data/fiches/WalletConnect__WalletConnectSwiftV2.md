---
schema: 1
depot: WalletConnect/WalletConnectSwiftV2
source_readme_sha: c9d26ccacaf9a1cf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# WalletConnect/WalletConnectSwiftV2

> **SDK Swift déprécié reliant portefeuilles et applications décentralisées via WalletConnect.**

## Le problème
Connecter un portefeuille mobile à une application décentralisée demande un protocole de session et un relais.

## Ce que ça fait vraiment
Gère les sessions (Sign) au-dessus d'un relais WebSocket, avec une interface modale et des notifications. Des applications d'exemple illustrent les deux côtés. Le README ne contient plus qu'un avis de dépréciation.

## Comment c'est branché
```mermaid
flowchart TD
  WA["Example/WalletApp"] --> SG["Sources/WalletConnectSign"]
  MO["Sources/WalletConnectModal"] --> SG
  SG --> RL["Sources/WalletConnectRelay"]
  SG --> UT["Sources/WalletConnectUtils"]
  NT["Sources/WalletConnectNotify"] --> RL
  RL --> UT
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Fin de vie annoncée au 17 février 2025. Guide de migration sur docs.reown.com.

## Ce que ce n'est pas
Ce n'est plus un SDK à adopter : WalletConnect Inc est devenue Reown et les paquets ont migré.

## Alternatives
Les équivalents Reown, indiqués par le guide de migration ; aucun dépôt n'est nommé.

## Pour toi
À ignorer : dépôt archivé, et le sujet crypto mobile est loin de ton profil.

