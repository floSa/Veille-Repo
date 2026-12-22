---
schema: 1
depot: JannisX11/snowstorm
source_readme_sha: 22e6e98dd1d6e2f2
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# JannisX11/snowstorm

> **Éditeur de particules** pour Minecraft Bedrock, en web et en extension VS Code.

## Le problème
Écrire à la main les fichiers JSON de particules, sans aperçu, est lent.

## Ce que ça fait vraiment
La barre latérale modifie l'émetteur, les courbes et les événements, et l'aperçu les rejoue.
Importe et exporte les fichiers JSON.
L'extension VS Code réutilise la même application web.

## Comment c'est branché
```mermaid
flowchart TD
  A["App.vue"] --> B["Sidebar.vue"]
  A --> C["Preview.vue"]
  B --> D["emitter.js"]
  B --> E["curves.js"]
  F["import.js"] --> D
  D --> G["export.js"]
  H["snowstormEditor.js"] --> A
```

## Essayer
```bash
npm install
npm run watch
```

## Coût et pièges
Gratuit. En local, servir l'application avec un serveur comme `npx serve`.

## Ce que ce n'est pas
Ce n'est pas un éditeur pour l'édition Java.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est de la création de contenu pour un jeu.

