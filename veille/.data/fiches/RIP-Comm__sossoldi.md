---
schema: 1
depot: RIP-Comm/sossoldi
source_readme_sha: 0fadfe2f7ac92479
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# RIP-Comm/sossoldi

> **Application Flutter** de suivi de patrimoine et de dépenses, pour remplacer un tableur personnel.

## Le problème
Suivre comptes, dépenses et investissements dans un tableur est fastidieux et demande de savoir le construire.

## Ce que ça fait vraiment
Les données sont stockées localement dans une base SQLite avec migrations.
La première phase vise dépenses, revenus, soldes, statistiques de base et tableau de bord.
Le code contient aussi des services de sauvegarde et de connexion bancaire Enable Banking ; investissements, taxes et multidevise sont annoncés comme objectifs.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> routes["routes.dart"]
  routes --> dash["dashboard_page.dart"]
  dash --> prov["providers"]
  prov --> db["sossoldi_database.dart"]
  db --> mig["migrations"]
  bank["enable_banking"] --> db
  bak["backup_service.dart"] --> db
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Pas encore de version stable ; la connexion bancaire PSD2 passe par un service tiers.

## Ce que ce n'est pas
Ce n'est pas un produit fini : la liste de fonctions est en partie un plan.
Ce n'est pas un service en ligne.

## Alternatives
Aucune alternative nommée dans le README, hormis le tableur qu'elle veut remplacer.

## Pour toi
À ignorer pour un profil data : application personnelle encore incomplète, sans brique réutilisable pour tes pipelines.

