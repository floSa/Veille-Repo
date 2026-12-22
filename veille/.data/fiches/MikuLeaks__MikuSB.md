---
schema: 1
depot: MikuLeaks/MikuSB
source_readme_sha: 32c93a736bd83dcc
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# MikuLeaks/MikuSB

> **Émulateur local de serveur d'un jeu vidéo à donjons, pour la recherche et les tests.**

## Le problème
Étudier le comportement d'un client de jeu en ligne sans serveur à soi est impossible. Ce projet en fournit un substitut local.

## Ce que ça fait vraiment
Une application .NET lance un serveur HTTP de distribution, un serveur de jeu TCP et un proxy local facultatif sur `127.0.0.1:8888`.
Connexion, inventaire, personnages, armes et entrée dans certaines étapes sont gérés.
Combat complet, missions, gacha et multijoueur ne le sont pas.

## Comment c'est branché
```mermaid
flowchart TD
  PX["Proxy/ProxyServer.cs"] --> SS["SdkServer.cs"]
  LIS["Server/Listener.cs"] --> TCP["TcpSharp/SocketListener.cs"]
  TCP --> HM["Server/Packet/HandlerManager.cs"]
  HM --> CGS["Server/CallGS/CallGSRouter.cs"]
  CGS --> PI["Game/Player/PlayerInstance.cs"]
  PI --> DBH["Common/Database/DatabaseHelper.cs"]
```

## Essayer
```bash
dotnet build
```
Il faut ensuite renseigner `GamePath` dans `Config.json`, lancer le serveur puis la commande `game`.

## Coût et pièges
Gratuit, avec le SDK .NET 10 (le README annonce une application `net9.0`). Le jeu et ses données ne sont pas fournis.

## Ce que ce n'est pas
Ce n'est pas un moyen d'accéder aux services officiels ni de les exploiter commercialement, le README l'exclut. La boucle de jeu est incomplète. Les droits du jeu restent à leurs propriétaires.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car l'émulation de serveur de jeu n'apporte rien à un travail data ou IA et pose une question de droits.

