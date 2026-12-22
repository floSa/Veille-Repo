---
schema: 1
depot: rnmapbox/maps
source_readme_sha: ad5552ba14b23dda
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node, clé d'API, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# rnmapbox/maps

> **Bibliothèque React Native communautaire pour afficher des cartes Mapbox sur iOS et Android.**

## Le problème
Les SDK cartographiques Mapbox sont natifs.
Sans pont, une application React Native doit écrire du code iOS et Android.

## Ce que ça fait vraiment
Des composants JavaScript (MapView, Camera, couches, sources) appellent des modules natifs.
Cartes hors ligne, terrain 3D, mocks pour Jest et une version web.
La navigation pas à pas vit dans un paquet séparé.

## Comment c'est branché
```mermaid
flowchart TD
  idx["index.js / src/Mapbox.ts"] --> comps["src/components"]
  comps --> specs["src/specs"]
  specs --> andr["android/src"]
  specs --> ios["ios/RNMBX"]
  style["style-spec/v8.json"] --> gen["scripts/autogenerate.mjs"]
  gen --> comps
```

## Essayer
```bash
yarn run ios
yarn run android
```

## Coût et pièges
Un jeton d'accès Mapbox est obligatoire ; le tarif relève de Mapbox et n'est pas détaillé ici.
React Native 0.79 ou plus ; le README cherche des mainteneurs.

## Ce que ce n'est pas
Ce n'est pas un produit officiel Mapbox.
Ce n'est pas un moteur cartographique libre et autonome.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est une brique d'application mobile, sans intérêt tant que tu ne développes pas en React Native.

