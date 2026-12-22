---
schema: 1
depot: EltonChou/TwitterMediaHarvest
source_readme_sha: 3d1b9fd0b59f162c
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# EltonChou/TwitterMediaHarvest

> **Une extension de navigateur qui télécharge images et vidéos de X en un clic.**

## Le problème
X ne propose pas de téléchargement simple des médias en taille originale.

## Ce que ça fait vraiment
Télécharge en taille originale sans connexion ni service tiers.
Nom de fichier personnalisable et historique des téléchargements.
Révélation automatique des contenus sensibles, en option.
S'intègre à Aria2 Explorer.

## Comment c'est branché
```mermaid
flowchart TD
  W["webpack.config.mjs"] --> M["manifest.json"]
  M --> E["eventHandlers"]
  E --> D["domain eventPublisher.ts"]
  D --> I["infra browserNotifier.ts"]
  P["pages options et popup"] --> L["libs storageProxy.ts"]
  T["e2e/features"] --> P
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Licence non identifiée par GitHub.
Les médias téléchargés restent soumis aux droits de leurs auteurs.

## Ce que ce n'est pas
Ce n'est pas un outil de collecte massive ni une API d'extraction de X.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour constituer un jeu de données, puisqu'il fonctionne au clic, média par média.

