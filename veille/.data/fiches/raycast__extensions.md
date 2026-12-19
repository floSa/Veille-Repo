---
schema: 1
depot: raycast/extensions
source_readme_sha: e824a29393995156
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# raycast/extensions

> Dépôt de toutes les extensions du Store Raycast, pour qui veut en publier une.

## Le problème
Raycast pilote des outils au clavier, mais chaque outil a besoin d'une extension écrite et partagée.

## Ce que ça fait vraiment
Le README est très court. Il dit que le dépôt contient les extensions du Store Raycast, avec de la documentation et des exemples pour étendre Raycast en React. Le détail (commandes, structure) n'est pas documenté ici ; il renvoie à developers.raycast.com.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Développeur"] --> B["Extension (React)"]
  B --> C["Dépôt raycast/extensions"]
  C --> D["Store Raycast"]
  D --> E["Utilisateur Raycast"]
```

## Essayer
```bash
# Aucune commande documentée dans le README : voir https://developers.raycast.com
```

## Coût et pièges
L'application Raycast est nécessaire pour utiliser les extensions : la fiche ne dit rien de plus sur son coût ni sa plateforme. Le dépôt compte plus de 1 600 issues ouvertes.

## Ce que ce n'est pas
Pas une application autonome : c'est le catalogue des extensions, pas Raycast lui-même.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile uniquement si tu utilises déjà Raycast et veux y brancher tes outils, sinon sans intérêt.

