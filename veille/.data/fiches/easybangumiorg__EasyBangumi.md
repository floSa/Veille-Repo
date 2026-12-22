---
schema: 1
depot: easybangumiorg/EasyBangumi
source_readme_sha: 12109a1b70bd9394
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# easybangumiorg/EasyBangumi

> Lecteur Android d'animes à sources ajoutables, projet d'apprentissage de Jetpack Compose.

## Le problème
Regrouper recherche, suivi et lecture d'animes depuis des sources choisies par l'utilisateur.

## Ce que ça fait vraiment
Recherche, favoris, historique, lecture accélérée, projection et téléchargement.
Les sources de contenu sont des scripts JS avec un marché de plugins.
Aucune vidéo n'est fournie.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> EP["easy-player2"]
  APP --> UP["lib_upnp"]
  APP --> IS["inner_source"]
  TL["tools"] --> IS
  GR["gradle"] --> BSR["buildSrc"]
  BSR --> APP
```

## Essayer
Aucune commande documentée : le projet ne fournit ni paquet ni téléchargement, il faut le compiler.

## Coût et pièges
Gratuit, GPL-3.0. La légalité du contenu ajouté est à votre charge ; documentation en chinois.

## Ce que ce n'est pas
Pas un service de streaming.
Pas une application distribuée officiellement.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : loisir mobile, sans apport data ou IA.

