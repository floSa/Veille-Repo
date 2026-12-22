---
schema: 1
depot: cyb3rfox/Aurora-Incident-Response
source_readme_sha: a13d86526492a168
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# cyb3rfox/Aurora-Incident-Response

> Application de bureau qui documente les enquêtes de réponse à incident, pour analystes sécurité.

## Le problème
Le suivi d'une enquête dans un grand tableur fait perdre de vue les constats, les tâches et les trous.

## Ce que ça fait vraiment
Application Electron en JavaScript qui consigne constats et tâches, affiche une chronologie et les mouvements latéraux, importe et exporte du CSV, et s'intègre à MISP et VirusTotal. Les fichiers partagés sont gérés par un verrou et une sauvegarde automatique.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.js"] --> IDX["src/index.html"]
  IDX --> GUI["gui_definitions.js"]
  GUI --> CTRL["controller.js"]
  CTRL --> DATA["data.js"]
  IMP["import.js"] --> DATA
  CTRL --> MISP["misp.js"]
  CTRL --> VT["virustotal.js"]
```

## Essayer
```bash
git clone https://github.com/cyb3rfox/Aurora-Incident-Response
cd Aurora-Incident-Response/src
npm install electron@4.0.6
node_modules/.bin/electron .
```

## Coût et pièges
Gratuit, Apache-2.0. Le projet est mené sur le temps libre, sur Electron 4.0.6, très ancien, et sans mise à jour depuis 2023.

## Ce que ce n'est pas
Ce n'est ni un outil de collecte de preuves ni un SIEM : on y saisit ce qu'on a trouvé ailleurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : hors profil data, et la base Electron vieillie pose un risque pour des données d'enquête.

