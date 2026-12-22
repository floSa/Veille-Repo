---
schema: 1
depot: anghunk/linuxdo-scripts
source_readme_sha: ee2d3b4ecbfc0f69
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# anghunk/linuxdo-scripts

> **Extension de navigateur qui enrichit le forum LinuxDo, avec aides IA.**

## Le problème
L'interface du forum manque de confort et d'outils de lecture.
Les membres assidus veulent les ajouter.

## Ce que ça fait vraiment
Une extension Vue construite avec WXT, qui injecte son interface dans les pages.
Réglages stockés dans IndexedDB, partage, favoris et popup.
Disponible pour Chrome et Firefox.

## Comment c'est branché
```mermaid
flowchart TD
  wxt["wxt.config.ts"] --> cont["content.js"]
  wxt --> bg["background.ts"]
  cont --> app["App.vue"]
  app --> set["SettingComponents"]
  set --> db["indexedDBStorage.js"]
  bg --> pop["PopupViews"]
```

## Essayer
```bash
git clone https://github.com/anghunk/linuxdo-scripts.git
cd linuxdo-scripts
npm install
npm run dev
```

## Coût et pièges
Node 22.12 pour développer.
L'auteur a arrêté la maintenance active.

## Ce que ce n'est pas
Ce n'est pas un outil généraliste : il vise LinuxDo et idcflare.com.
Aucun support n'est à attendre.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : extension d'un forum chinois, non maintenue, hors de ton usage.

