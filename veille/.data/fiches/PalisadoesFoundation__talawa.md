---
schema: 1
depot: PalisadoesFoundation/talawa
source_readme_sha: edf1f21eea06d2af
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# PalisadoesFoundation/talawa

> **Application mobile** Flutter de gestion de membres, groupes et événements pour associations et entreprises.

## Le problème
Une organisation doit gérer adhérents, groupes, inscriptions et réservations sans multiplier les outils.

## Ce que ça fait vraiment
Client mobile de la plateforme Talawa : adhésions, groupes, inscriptions aux événements, réunions récurrentes, réservation de locaux.
Il dépend de talawa-api ; l'administration se fait avec talawa-admin.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> views["lib/views"]
  views --> vm["lib/view_model"]
  vm --> serv["lib/services"]
  serv --> mod["lib/models"]
  loc["lib/locator.dart"] --> vm
  test["test/"] --> vm
```

## Essayer
Aucune commande dans le README ; les étapes sont dans INSTALLATION.md.

## Coût et pièges
Gratuit, mais il faut déployer le serveur talawa-api. Projet pédagogique alimenté par des stages étudiants.

## Ce que ce n'est pas
Pas autonome : sans l'API, l'application ne sert à rien.
Pas un réseau social grand public.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : gestion associative mobile, sans brique data ou IA.

