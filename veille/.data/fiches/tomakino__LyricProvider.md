---
schema: 1
depot: tomakino/LyricProvider
source_readme_sha: 4d2690cc5e89ee53
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# tomakino/LyricProvider

> **Modules Xposed Android qui fournissent les paroles de nombreux lecteurs de musique.**

## Le problème
Les paroles restent enfermées dans chaque application de musique. Un afficheur externe ne peut pas les récupérer uniformément.

## Ce que ça fait vraiment
Propose un module par application (Apple Music, NetEase, QQ Music, Spotify, Poweramp, MusicFree, etc.). Des fournisseurs génériques couvrent la recherche en ligne, le format Meizu et les paroles de mode voiture. Selon la plateforme, le texte est synchronisé mot à mot et traduit. Documentation en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  BL["build-logic/convention"] --> AM["platform/apple-music"]
  CB["common/base"] --> AM
  CC["common/codec"] --> NE["platform/163-music"]
  CB --> PA["platform/poweramp"]
  CB --> CP["universal/cloud-provider"]
  PM["protocol/meizu"] --> MP["universal/meizu-provider"]
  PC["protocol/car"] --> CA["universal/car-provider"]
```

## Essayer
Aucune commande documentée. Installer l'APK des Releases, l'activer dans LSPosed, choisir les applications visées, puis les redémarrer.

## Coût et pièges
Nécessite un Android avec LSPosed (accès système modifié). Le module NetEase exige l'API moderne 101 ou plus ; les autres restent en API Legacy. Certaines apps imposent le mode paroles voiture.

## Ce que ce n'est pas
Ce n'est pas un lecteur de musique ni un afficheur de paroles autonome. Ne fonctionne pas sans framework Xposed. Il injecte du code dans des applications tierces.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utilitaire Android personnel, sans lien avec la donnée ou le MLOps.

