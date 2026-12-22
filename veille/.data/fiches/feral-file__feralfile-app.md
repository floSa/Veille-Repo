---
schema: 1
depot: feral-file/feralfile-app
source_readme_sha: 8e5d955663f77ecd
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, licence à vérifier]
verdict: ignorer
---

# feral-file/feralfile-app

> **Application Flutter archivée** pour collectionner et diffuser de l'art numérique lié à Ethereum et Tezos.

## Le problème
Les œuvres numériques achetées sont dispersées et difficiles à afficher sur un écran.

## Ce que ça fait vraiment
Regroupe des collections Ethereum et Tezos, classe images, vidéos et œuvres interactives.
Diffuse vers des écrans compatibles, avec le téléphone comme télécommande.
`main.dart` lance les écrans, qui utilisent widgets, services et une base ObjectBox.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["lib/screen"]
  S --> V["lib/view"]
  S --> U["lib/util"]
  U --> MD["lib/model"]
  MD --> DB["lib/objectbox-model.json"]
  M --> P["ios, android, macos, windows"]
```

## Essayer
```bash
git submodule update --init --recursive
cp .env.example .env
cp .env.secret.example .env.secret
flutter run --flavor inhouse
```

## Coût et pièges
L'environnement de développement et les identifiants sont à demander à l'équipe Feral File.
Le dépôt n'est plus maintenu : le développement continue dans feral-file/ff-app.

## Ce que ce n'est pas
Pas un portefeuille autonome ni un projet actif.
La licence n'est pas identifiée par GitHub.

## Alternatives
- feral-file/ff-app : successeur désigné par le README.

## Pour toi
À ignorer : application grand public archivée, hors sujet data et IA.

