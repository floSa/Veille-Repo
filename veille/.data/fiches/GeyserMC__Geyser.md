---
schema: 1
depot: GeyserMC/Geyser
source_readme_sha: 6b65c030752c4eca
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# GeyserMC/Geyser

> **Proxy** permettant aux joueurs Minecraft Bedrock de rejoindre des serveurs Java.

## Le problème
Les deux éditions de Minecraft utilisent des protocoles incompatibles.
Les joueurs ne peuvent pas partager un serveur.

## Ce que ça fait vraiment
Traduit les paquets entre client Bedrock et serveur Java, en suivant les sessions et l'état du monde.
Gère skins, packs de ressources, commandes et extensions.
Plusieurs adaptateurs de plateforme permettent de l'héberger.

## Comment c'est branché
```mermaid
flowchart TD
  B["Client Bedrock"] --> P["Platform Adapters"]
  P --> R["Geyser Runtime"]
  R --> N["Protocol Bridge"]
  N --> J["Serveur Java"]
  N --> S["Session Manager"]
  E["Extension Manager"] --> EV["Event Bus"]
```

## Essayer
```bash
git submodule update --init --recursive
gradlew build
```
Les binaires prêts à l'emploi sont sur le site.

## Coût et pièges
Gratuit, MIT. Besoin réel : Java et un serveur Minecraft Java à rejoindre.

## Ce que ce n'est pas
Tout ne fonctionne pas parfaitement : le mouvement et certains drapeaux d'entités restent imparfaits.
Certaines différences entre éditions ne peuvent pas être corrigées.

## Alternatives
DragonProxy : pionnier de la traduction de protocole, cité en remerciement.

## Pour toi
À ignorer : service pour joueurs, hors de ton périmètre.

