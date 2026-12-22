---
schema: 1
depot: cfw-guide/ios.cfw.guide
source_readme_sha: ce2d46ad50ef8e55
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# cfw-guide/ios.cfw.guide

> **Guide web de modification d'iOS, de l'état d'origine au jailbreak.**

## Le problème
Les méthodes de jailbreak varient selon l'appareil et la version, et les tutoriels épars sont vite périmés.

## Ce que ça fait vraiment
Site VuePress de pages Markdown par langue.
Des listes d'appareils en JSON alimentent des pages générées dynamiquement.
Les traductions passent par Crowdin.

## Comment c'est branché
```mermaid
flowchart TD
  EN["docs/en_US"] --> CFG["config.js"]
  DEV["deviceList.js"] --> PLG["plugins/dynamicPages"]
  JBJ["jailbreak.js"] --> PLG
  CFG --> TH["emiyl-theme"]
  CW["crowdin.yaml"] --> IT["docs/it_IT"]
```

## Essayer
```bash
git clone https://github.com/cfw-guide/ios.cfw.guide.git --recursive
cd ios.cfw.guide
yarn install
yarn dev
```

## Coût et pièges
Gratuit, Node 12 et Yarn 1 pour lancer le site. Suivre le guide fait peser les risques sur l'appareil.

## Ce que ce n'est pas
Ce n'est pas un outil de jailbreak mais de la documentation. Les traductions ne se proposent pas par pull request.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car modifier un iPhone n'a pas de rapport avec ton métier.

