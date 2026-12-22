---
schema: 1
depot: mihonapp/mihon
source_readme_sha: 34e504a16347eb0e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# mihonapp/mihon

> **Lecteur de mangas** et bandes dessinées sur Android, pour lecteurs gérant une bibliothèque.

## Le problème
Suivre ses séries et leurs nouveaux chapitres à la main est fastidieux.

## Ce que ça fait vraiment
Lit du contenu local avec plusieurs modes de lecture.
Organise la bibliothèque, planifie les mises à jour et fait des sauvegardes.
Se synchronise avec des services de suivi comme MyAnimeList ou AniList.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Écrans"] --> D["Domaine Manga"]
  D --> DB["SQLDelight"]
  E["Extension System"] --> S["Source System"]
  S --> H["HTTP Client"]
  DL["Download System"] --> F["Fichiers"]
  T["Track System"] --> X["Services de suivi"]
```

## Essayer
Aucune commande documentée : téléchargement de l'application.

## Coût et pièges
Android 8.0 minimum. La légalité du contenu dépend des sources ajoutées par l'utilisateur.

## Ce que ce n'est pas
L'application n'héberge aucun contenu et n'est affiliée à aucun fournisseur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir de lecture, sans rapport avec data, IA ou MLOps.

