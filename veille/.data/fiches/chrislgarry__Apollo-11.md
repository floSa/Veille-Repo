---
schema: 1
depot: chrislgarry/Apollo-11
source_readme_sha: 1080ef1164dd5fc6
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# chrislgarry/Apollo-11

> **Code source transcrit** de l'ordinateur de guidage d'Apollo 11, à valeur historique.

## Le problème
Le code de guidage d'origine n'existait que sur des listings papier, difficiles à consulter.

## Ce que ça fait vraiment
Deux programmes en assembleur AGC : Comanche055 pour le module de commande et Luminary099 pour le module lunaire.
Les contributions corrigent les écarts entre la transcription et les scans.
Le README indique le domaine public.

## Comment c'est branché
```mermaid
flowchart TD
  cm["Comanche055/MAIN.agc"] --> exec["EXECUTIVE.agc"]
  lm["Luminary099/MAIN.agc"] --> exec
  exec --> interp["INTERPRETER.agc"]
  exec --> wait["WAITLIST.agc"]
  lm --> landing["THE_LUNAR_LANDING.agc"]
  lm --> ascent["ASCENT_GUIDANCE.agc"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
Aucune commande documentée ici : la compilation passe par Virtual AGC et l'assembleur yaYUL.

## Coût et pièges
Gratuit. GitHub n'identifie pas la licence, le README la dit du domaine public.

## Ce que ce n'est pas
Pas un logiciel à exécuter tel quel ni une base réutilisable. Les liens entre modules du schéma n'ont pas été vérifiés dans le code.

## Alternatives
- rburkey2005/virtualagc : pour compiler et simuler ces programmes.

## Pour toi
Curiosité d'histoire de l'informatique, sans aucune application à ton métier.

