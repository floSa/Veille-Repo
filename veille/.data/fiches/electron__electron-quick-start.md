---
schema: 1
depot: electron/electron-quick-start
source_readme_sha: dbdd78affc05857e
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# electron/electron-quick-start

> **Gabarit minimal Electron**, renommé minimal-repro, pour reproduire un bug.

## Le problème
Un bug noyé dans une grosse application est difficile à comprendre et à signaler.

## Ce que ça fait vraiment
Fournit le strict nécessaire : `package.json`, `main.js`, `preload.js` et une page HTML.
`main.js` est le processus principal et crée la fenêtre.
La page est le processus de rendu, `preload.js` s'exécute avant elle.
On y ajoute seulement le code qui montre le problème.

## Comment c'est branché
```mermaid
flowchart TD
  pkg["package.json"] --> main["main.js"]
  main --> pre["preload.js"]
  main --> html["index.html"]
  html --> js["renderer.js"]
  html --> css["styles.css"]
```

## Essayer
```bash
git clone https://github.com/electron/minimal-repro
cd minimal-repro
npm install
npm start
```

## Coût et pièges
Gratuit, CC0. Il faut Git et Node.js ; le README renvoie à un guide pour le Bash Linux sous Windows.

## Ce que ce n'est pas
Plus un point de départ d'application : le README renvoie vers Electron Forge.
Aucun empaquetage ni mise à jour automatique.

## Alternatives
- Electron Forge : pour démarrer une vraie application.
- Electron Fiddle : pour tester de petites expériences sans cloner.

## Pour toi
À ignorer : gabarit de rapport de bug Electron, hors du champ data et IA.

