---
schema: 1
depot: beeradmoore/dlss-swapper
source_readme_sha: ad303f35fb8e9877
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# beeradmoore/dlss-swapper

> **Outil Windows pour remplacer les bibliothèques DLSS, FSR et XeSS des jeux installés.**

## Le problème
Les jeux embarquent parfois une version ancienne de ces bibliothèques, et les remplacer à la main est risqué.

## Ce que ça fait vraiment
Découvre les jeux de Steam, GOG, Epic, Ubisoft, Xbox et Battle.net, télécharge ou importe des versions de DLL, les applique et permet de restaurer l'original.

## Comment c'est branché
```mermaid
flowchart TD
  ui["GameGridPageModel.cs"] --> gm["GameManager.cs"]
  gm --> libs["IGameLibrary.cs"]
  gm --> game["Game.cs"]
  game --> db["Database.cs"]
  game --> dll["DLLManager.cs"]
  dll --> dl["FileDownloader.cs"]
```

## Essayer
```bash
winget install --id=beeradmoore.dlss-swapper -e
```

## Coût et pièges
Windows 10 build 19041. Un échange peut empêcher un jeu de démarrer. Le README alerte contre des sites imitant le projet. GPL-3.0.

## Ce que ce n'est pas
N'ajoute pas DLSS à un jeu qui ne le gère pas et ne garantit aucun gain.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de joueur, sans intérêt pour le travail sur GPU en IA.

