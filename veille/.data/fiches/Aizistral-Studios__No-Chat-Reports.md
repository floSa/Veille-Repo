---
schema: 1
depot: Aizistral-Studios/No-Chat-Reports
source_readme_sha: f0cd72057cf53a0b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Aizistral-Studios/No-Chat-Reports

> **Mod Minecraft** qui retire les signatures des messages pour empêcher le signalement du chat.

## Le problème
Depuis la version 1.19, chaque message est signé et lié au compte Microsoft.
Certains joueurs et serveurs refusent ce signalement.

## Ce que ça fait vraiment
Il fonctionne sur Fabric et Forge, côté client, serveur ou les deux, avec un comportement différent dans chaque cas.
Il supprime les signatures, désactive la télémétrie côté client et propose un chiffrement du chat.
La configuration est en fichiers JSON.

## Comment c'est branché
```mermaid
flowchart TD
  GP["gradle.properties"] --> B["build.gradle"]
  B --> SRC["src/main"]
  SRC --> F["forge/src"]
  SRC --> N["neoforge/src"]
  CL["docs/CHANGELOG.md"] --> H["docs/changelog.html"]
```

## Essayer
Aucune commande documentée : télécharger la version correspondant au chargeur de mods et à la version du jeu.

## Coût et pièges
Gratuit. Un serveur avec `enforce-secure-profile` activé limite ou refuse les clients sans signature. Des plugins imitent le nom sans lien avec l'auteur.

## Ce que ce n'est pas
Pas un contournement forcé : côté client, il reste soumis à ce que le serveur autorise.
Ce n'est pas un anonymat complet.

## Alternatives
Aucune citée dans le README pour le même usage.

## Pour toi
À ignorer, car c'est un mod de jeu sans rapport avec la data ou l'IA.

