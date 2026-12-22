---
schema: 1
depot: BOINC/boinc
source_readme_sha: 61308f31ad0460ad
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# BOINC/boinc

> **Plateforme** de calcul volontaire répartissant des tâches sur des ordinateurs prêtés, pour projets scientifiques.

## Le problème
Certains calculs scientifiques dépassent les moyens d'un laboratoire, alors que des machines personnelles restent inactives.

## Ce que ça fait vraiment
Un serveur de projet planifie et distribue les tâches ; un client installé chez le volontaire les récupère et les exécute.
Un gestionnaire graphique et une application Android pilotent le client.
Des wrappers VirtualBox et Docker permettent d'envelopper des applications existantes.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["html/user et html/ops"] --> SCH["sched"]
  CLT["client"] --> SCH
  GUI["clientgui"] --> CLT
  AND["android/BOINC"] --> CLT
  SMP["samples"] --> CLT
  SCH --> LIB["lib"]
  CLT --> LIB
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au site BOINC pour donner sa puissance de calcul et au wiki pour le reste.

## Coût et pièges
Gratuit, LGPL-3.0. Héberger un projet implique un serveur et de l'exploitation.
Les contributeurs cèdent leurs droits d'auteur à l'Université de Californie.

## Ce que ce n'est pas
Pas un cluster ni un service de calcul à louer : la capacité dépend de la participation de volontaires.
Pas adapté d'office à des données sensibles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder en tête pour des calculs massivement parallèles et non confidentiels ; pour du ML courant, un cluster ou le cloud reste plus simple.

