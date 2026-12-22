---
schema: 1
depot: VirgilClyne/iRingo
source_readme_sha: 882af6781c10332a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# VirgilClyne/iRingo

> **Modules de réécriture réseau pour débloquer des services Apple**, sur iOS, macOS et watchOS.

## Le problème
Certaines fonctions Apple (météo, cartes, Siri, TV) sont limitées selon la région ou la version.

## Ce que ça fait vraiment
Modules indépendants pour Loon, Surge, Stash et d'autres clients, basés sur réécriture, scripts et MitM.
Panneau de configuration via BoxJs.
Ce dépôt ne contient que la page d'accueil : le code vit dans des dépôts externes référencés par `.gitmodules`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans code interne visible.
```mermaid
flowchart TD
  RD["README.md"] --> GM[".gitmodules"]
  GM --> MOD["Depots de modules"]
  MOD --> CLI["Loon, Surge, Stash"]
  BOX["BoxJs"] --> MOD
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut un client proxy compatible, certains payants, et activer le MitM : le trafic HTTPS visé est alors déchiffré sur l'appareil.
La prise en charge de Shadowrocket est partielle.

## Ce que ce n'est pas
Ce n'est pas un logiciel autonome ni un produit Apple.
Une mise à jour système peut casser un module ; les anciens tutoriels vidéo sont dépassés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : personnalisation d'appareils Apple avec interception du trafic, sans lien avec un métier data.

