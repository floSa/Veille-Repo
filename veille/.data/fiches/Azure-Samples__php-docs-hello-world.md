---
schema: 1
depot: Azure-Samples/php-docs-hello-world
source_readme_sha: 2f197f3ccb67c3b8
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [compte à créer]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# Azure-Samples/php-docs-hello-world

> **Exemple minimal** de page PHP Hello World pour débuter avec Azure App Service.

## Le problème
Il faut un projet jetable pour vérifier qu'un premier déploiement fonctionne.

## Ce que ça fait vraiment
Un fichier `index.php` renvoie une page Hello World.
Azure App Service l'exécute à chaque requête.

## Comment c'est branché
```mermaid
flowchart TD
  HTTP["Requête HTTP"] --> ASV["Azure App Service"]
  ASV --> SRV["Interpréteur PHP"]
  SRV --> IDX["index.php"]
  README["README.md"] --> ASV
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Un compte Azure est nécessaire ; la facturation dépend du plan App Service choisi.
Il faut PHP côté service.

## Ce que ce n'est pas
Pas un modèle d'application : ni tests, ni structure, ni sécurité.
Le dernier push remonte à 2024.

## Alternatives
Non documenté.

## Pour toi
À ignorer : démonstration PHP sans intérêt pour un profil data ou MLOps.

