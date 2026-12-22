---
schema: 1
depot: upscayl/upscayl
source_readme_sha: 4f3467e3748517bd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# upscayl/upscayl

> **Une application de bureau qui agrandit des images basse résolution avec des modèles IA.**

## Le problème
Agrandir une petite image avec un outil classique la rend floue ou pixelisée.
Utiliser un modèle de super-résolution à la main demande de l'installation.

## Ce que ça fait vraiment
L'utilisateur choisit une image ou un dossier, un modèle et les options de sortie.
L'interface Electron lance un exécutable fondé sur Real-ESRGAN et Vulkan, en simple, en lot ou en double passe.
Elle suit la progression, compare avant et après, copie les métadonnées et accepte des modèles personnalisés.

## Comment c'est branché
```mermaid
flowchart TD
  UI["renderer/pages/index.tsx"] --> PRE["preload.ts"]
  PRE --> MAIN["electron/index.ts"]
  MAIN --> ONE["image-upscayl.ts"]
  MAIN --> BATCH["batch-upscayl.ts"]
  ONE --> SP["spawn-upscayl.ts"]
  BATCH --> SP
```

## Essayer
```bash
brew install --cask upscayl
git clone https://github.com/upscayl/upscayl
npm install
npm run start
```

## Coût et pièges
Gratuit. Une carte graphique compatible Vulkan est nécessaire ; la plupart des puces intégrées et les CPU ne conviennent pas.

## Ce que ce n'est pas
Il ne corrige ni le flou de mise au point ni le bougé : les détails ajoutés sont devinés par le modèle.
À ne pas utiliser pour restituer une information fidèle.

## Alternatives
- upscayl-ncnn : l'outil en ligne de commande, pour automatiser des lots.

## Pour toi
À surveiller : pratique pour agrandir des visuels ou préparer des images, mais prudence sur des données d'entraînement ou d'analyse.

