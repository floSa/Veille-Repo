---
schema: 1
depot: horizon-rust/horizon
source_readme_sha: 1812718bea5e81a4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: payant
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# horizon-rust/horizon

> **Réécriture de Minecraft en Rust**, client et serveur, pour joueurs possédant le jeu.

## Le problème
Le jeu Java peut être gourmand et lent à démarrer, côté client comme serveur.

## Ce que ça fait vraiment
Client et serveur annoncés compatibles avec les mondes et serveurs Java Edition 26.3.
Il construit ses fichiers à partir du jeu acheté.
Un système de mods exécutés en WebAssembly et des shaders sont prévus.

## Comment c'est branché
```mermaid
flowchart TD
  LS["launcher/src"] --> CL["horizon-client"]
  CL --> RE["horizon-client-render"]
  CL --> WO["horizon-world"]
  CL --> WA["horizon-mod-wasm"]
  MH["mods/horizon"] --> WA
  RE --> TP["wgpu-hal"]
```

## Essayer
Aucune commande documentée : télécharger depuis playhorizon.dev ou les releases.

## Coût et pièges
Une copie de Minecraft: Java Edition est obligatoire. Projet très récent avec beaucoup de tickets ouverts.
Le README cite la LGPL v3 alors que le catalogue ne l'identifie pas.

## Ce que ce n'est pas
Pas un produit officiel Mojang ou Microsoft.
Les gains de performance affichés viennent du projet lui-même.

## Alternatives
Aucune alternative nommée dans le README hormis les mods Java cités en comparaison.

## Pour toi
Ignorer : c'est un jeu ; seul l'exercice d'ingénierie Rust et WebAssembly a un intérêt de curiosité.

