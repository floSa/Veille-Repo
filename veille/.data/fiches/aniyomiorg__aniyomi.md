---
schema: 1
depot: aniyomiorg/aniyomi
source_readme_sha: 7b0dd49464257e55
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé]
verdict: ignorer
---

# aniyomiorg/aniyomi

> **Application Android de lecture de mangas et de visionnage d'animés, dérivée de Mihon.**

## Le problème
Suivre et consulter mangas et animés depuis plusieurs sources demande des applications séparées.

## Ce que ça fait vraiment
Lit et joue des contenus locaux ou issus de sources en extensions.
Organise une bibliothèque en catégories, avec mises à jour planifiées et sauvegardes.
Synchronise la progression avec MyAnimeList, AniList, Kitsu et d'autres ; lecteur vidéo basé sur mpv-android.

## Comment c'est branché
```mermaid
flowchart TD
  user(("Utilisateur")) --> browse["Browse and search"]
  browse --> sources["Sources and extensions"]
  user --> lib["Library"]
  user --> reader["Reader"]
  user --> player["Player"]
  user --> track["External tracking"]
```

## Essayer
Aucune commande documentée dans le README : l'application se télécharge depuis le projet.

## Coût et pièges
Gratuit sous Apache-2.0, Android 8.0 minimum.
Le dépôt est archivé : plus de correctifs à attendre.

## Ce que ce n'est pas
Ne fournit aucun contenu : le README précise que l'application n'héberge rien et n'est liée à aucun fournisseur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application de loisir archivée, sans apport pour un profil data ou IA.

