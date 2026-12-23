---
schema: 1
depot: bmax121/APatch
source_readme_sha: ab489f16a4eada1b
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# bmax121/APatch

> **Solution de root** Android par patch du noyau, pour qui maîtrise son appareil.

## Le problème
Obtenir les droits root et étendre le noyau Android est délicat.
Il faut un outil qui patche le noyau et gère les droits et les modules.

## Ce que ça fait vraiment
L'application Android gère le patch, les droits root et deux sortes de modules : APM, proches de Magisk, et KPM, injectés dans le noyau.
Un démon Rust exécute les opérations privilégiées. Le cœur repose sur KernelPatch.

## Comment c'est branché
```mermaid
flowchart TD
  U((Utilisateur)) --> M[MainActivity.kt]
  M --> C[APatchCli.kt]
  C --> D[apd.rs]
  D --> CL[cli.rs]
  CL --> MO[module.rs]
  CL --> S[supercall.rs]
  S --> K[KernelPatch]
```

## Essayer
Aucune commande documentée : l'APK se télécharge depuis la section Releases.

## Coût et pièges
Gratuit. Le noyau doit avoir `CONFIG_KALLSYMS=y`, et la SuperKey donne plus de droits que root : une clé faible compromet l'appareil.
Patcher le noyau peut bloquer le démarrage et faire perdre la garantie.

## Ce que ce n'est pas
Pas compatible avec tous les noyaux.
La documentation est reconnue incomplète par le projet.

## Alternatives
- Magisk (nom cité sans chemin de dépôt) : la référence des modules dont APatch reprend le principe.
- KernelSU (nom cité sans chemin de dépôt) : la base de l'interface, autre solution de root par noyau.

## Pour toi
Ignorer : administration de bas niveau d'un téléphone, avec risque matériel et sans lien avec la data, l'IA ou le MLOps.

