---
schema: 1
depot: adrianhajdin/aora
source_readme_sha: d7f2d7e6680db1a0
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# adrianhajdin/aora

> Code d'accompagnement d'un tutoriel vidéo : application mobile React Native de partage de vidéos.

## Le problème
Apprendre à assembler une application mobile avec authentification et backend.

## Ce que ça fait vraiment
Application Expo : inscription par email, fil vidéo, recherche, publication et profil.
Le backend est Appwrite.
Styles en NativeWind et animations avec Animatable.

## Comment c'est branché
```mermaid
flowchart TD
  RL["app/_layout.jsx"] --> TB["app/(tabs)"]
  RL --> AU["app/(auth)"]
  RL --> GP["GlobalProvider.js"]
  GP --> AW["lib/appwrite.js"]
  TB --> UA["useAppwrite.js"]
  UA --> AW
  TB --> VC["VideoCard.jsx"]
```

## Essayer
```bash
git clone https://github.com/adrianhajdin/aora.git
cd aora
npm install
npm start
```

## Coût et pièges
Node, Expo Go et un projet Appwrite à créer. Aucune licence déclarée.

## Ce que ce n'est pas
Pas un produit ni un modèle maintenu : un support de cours figé depuis 2024.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : tutoriel mobile sans licence, hors data et MLOps.

