---
schema: 1
depot: GrimAnticheat/Grim
source_readme_sha: 8ae75bdad0f31cc5
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# GrimAnticheat/Grim

> **Anticheat Minecraft** côté serveur qui simule les mouvements possibles des joueurs, pour administrateurs de serveurs.

## Le problème
Les triches de mouvement et d'interaction gâchent un serveur public.
Des seuils approximatifs produisent des faux positifs avec la latence et les versions mélangées.

## Ce que ça fait vraiment
Le moteur rejoue les mouvements autorisés pour chaque version cliente, de 1.8 à 26.3.
Il maintient une réplique du monde par joueur à partir des paquets, compense la latence et l'inventaire, et tourne sur les threads Netty.
Les joueurs Geyser sont exemptés.

## Comment c'est branché
```mermaid
flowchart TD
  LV["libs.versions.toml"] --> COM["common : checks et simulation"]
  COM --> BUK["bukkit : Spigot Paper Folia"]
  COM --> FSH["fabric/shared"]
  FSH --> FINT["fabric/intermediary"]
  FSH --> FOFF["fabric/official"]
```

## Essayer
```bash
git clone https://github.com/GrimAnticheat/Grim.git
cd Grim
./gradlew build
```

## Coût et pièges
Demande Java 17 et un serveur Spigot, Paper, Folia ou Fabric.
Derrière un proxy, ViaVersion et Floodgate se placent sur le serveur de jeu, pas sur le proxy.

## Ce que ce n'est pas
La branche 2.0 open source est considérée comme complète : les évolutions dépendent de contributions ou de sponsoring.
Des checks supplémentaires (heuristiques) sont annoncés dans une version premium payante.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer pour un profil data, car c'est un plugin de jeu ; seule la simulation déterministe avec compensation de latence mérite un coup d'oeil.

