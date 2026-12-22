---
schema: 1
depot: vitozyf/lucky-draw
source_readme_sha: 889846eae4e90fb4
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# vitozyf/lucky-draw

> **Tirage au sort web** pour soirées d'entreprise, avec lots, noms et photos.

## Le problème
Organiser une tombola équitable et visible en salle demande un outil dédié.

## Ce que ça fait vraiment
Configure le nombre de participants et les lots.
Importe noms ou photos, tire 1, 5, tous ou un nombre choisi.
Permet d'annuler un gagnant et de réinitialiser ; version Windows hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  M1["src/main.js"] --> M2["App.vue"]
  M1 --> R1["router/index.js"]
  R1 --> V1["Home.vue"]
  V1 --> V2["LotteryConfig.vue"]
  V1 --> H1["algorithm.js"]
  V2 --> S1["store/index.js"]
  S1 --> H2["db.js"]
```

## Essayer
Aucune commande documentée : démo en ligne et installateur Windows.

## Coût et pièges
Gratuit, MIT. Au-delà de 100 000 participants l'initialisation est lente ; photos limitées à 150 ko. README en chinois.

## Ce que ce n'est pas
Pas un système certifié : « sans trucage » est l'affirmation de l'auteur.
Pas de serveur ni de multi-utilisateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : animation d'événement, sans apport technique pour la data.

