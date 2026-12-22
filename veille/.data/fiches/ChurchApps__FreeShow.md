---
schema: 1
depot: ChurchApps/FreeShow
source_readme_sha: 91057b14f1a65c0c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ChurchApps/FreeShow

> **Logiciel de présentation** libre pour projeter textes et médias, pensé pour les églises.

## Le problème
Les logiciels de projection en salle sont chers ou compliqués.

## Ce que ça fait vraiment
Application Electron et Svelte pour créer des diaporamas et les projeter.
Elle propose retour scène, télécommande par navigateur et médias, avec NDI, MIDI et OSC d'après le code.
Des serveurs web embarqués servent les vues distantes.

## Comment c'est branché
```mermaid
flowchart TD
  ui["src/frontend"] --> pre["preload.ts"]
  pre --> main["electron/index.ts"]
  main --> data["electron/data"]
  main --> out["electron/output"]
  main --> ndi["electron/ndi"]
  main --> srv["servers.ts"]
  srv --> stage["server/stage"]
```

## Essayer
```bash
npm install
npm start
```

## Coût et pièges
Gratuit. Compiler demande Node.js, Python 3.12 avec setuptools, et Visual Studio sous Windows ou `libfontconfig1-dev` sous Linux.

## Ce que ce n'est pas
Ce n'est pas un générateur de diapositives pour rapports.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : régie de projection, sans usage pour la data ou l'IA.

