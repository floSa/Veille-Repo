---
schema: 1
depot: InfinityLoop1308/PipePipe
source_readme_sha: fe3585d56206267f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# InfinityLoop1308/PipePipe

> **Un lecteur multimédia Android** dérivé de NewPipe, pour regarder YouTube et BiliBili.

## Le problème
L'application officielle impose publicités, sponsors intégrés et peu de contrôle sur le flux.
NewPipe n'offre pas toutes ces fonctions.

## Ce que ça fait vraiment
Intègre SponsorBlock et Return YouTube Dislike, avec filtres par mots-clés ou chaînes.
Gère AV1 et VP9, la lecture en arrière-plan, le chat en surimpression et le téléchargement de playlists.
Un cookie de connexion peut être configuré pour des usages précis.
Fork indépendant : il ne suit plus les évolutions de NewPipe.

## Comment c'est branché
Schéma simplifié d'après la fiche : le diagramme fourni reste au niveau des fonctions.
```mermaid
flowchart TD
  user["Utilisateur"] --> app["PipePipeClient"]
  app --> ext["PipePipeExtractor"]
  ext --> yt["YouTube"]
  ext --> bili["BiliBili"]
  app --> sb["SponsorBlock"]
  app --> ryd["Return YouTube Dislike"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, sous GPL-3.0. La connexion par cookie expose ton compte, et l'extraction peut casser quand les services changent.

## Ce que ce n'est pas
Ce n'est pas NewPipe ni un client officiel.
Son usage peut contrevenir aux conditions des plateformes.

## Alternatives
- NewPipe : le projet d'origine, si tu préfères sa philosophie.
- Tubular : fork qui suit la dernière version de NewPipe.

## Pour toi
À ignorer : application de loisir Android, sans rapport avec la data ou l'IA.

