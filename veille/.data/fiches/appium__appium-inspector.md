---
schema: 1
depot: appium/appium-inspector
source_readme_sha: 16f1f6f871b88f24
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# appium/appium-inspector

> **Inspecteur graphique** d'applications testées avec Appium, pour ingénieurs de test.

## Le problème
Trouver les sélecteurs d'éléments d'une application mobile à l'aveugle ralentit l'écriture des tests.

## Ce que ça fait vraiment
Affiche la capture d'écran et l'arbre source de l'application, permet d'interagir, de chercher des éléments et d'exécuter des commandes du pilote. Disponible en application de bureau ou en plugin du serveur Appium, avec intégrations de fournisseurs cloud.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/common"] --> B["app/web polyfills.js"]
  C["app/electron"] --> D["electron-builder.json"]
  E["electron.vite.config.mjs"] --> A
  E --> C
  F["plugins/index.mjs"] --> A
  G["test/e2e"] --> C
```

## Essayer
Aucune commande documentée : télécharger l'application depuis les releases ou installer le plugin selon son README.

## Coût et pièges
Il faut un serveur Appium en fonctionnement. L'ancienne version web à `inspector.appiumpro.com` n'est plus liée à l'équipe.

## Ce que ce n'est pas
Pas un cadre de test ni un remplacement d'Appium : c'est une interface d'inspection.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : réservé aux tests d'interfaces mobiles, rarement du ressort d'un profil data.

