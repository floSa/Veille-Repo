---
schema: 1
depot: m-lab/mlab-speedtest
source_readme_sha: b4fefda414b58dbe
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# m-lab/mlab-speedtest

> **Code du site** speed.measurementlab.net, test de débit internet de Measurement Lab.

## Le problème
Mesurer un débit avec des résultats versés à la recherche demande une interface web accessible à tous.

## Ce que ça fait vraiment
Site statique : `app.js` pilote la mesure, `gauge.js` affiche la jauge.
Traductions `.po` converties en JSON au build, langue choisie par paramètre, stockage ou navigateur.
Déploiement Firebase Hosting par GitHub Actions.

## Comment c'est branché
```mermaid
flowchart TD
H["src/index.html"] --> APP["app.js"]
APP --> G["gauge.js"]
APP --> I["i18n.js"]
PO["translations/languages"] --> J["po-to-json.js"]
J --> I
B["scripts/build.js"] --> FB["firebase.json"]
```

## Essayer
```bash
npm install
npm run build -- staging
python3 -m http.server -d dist
```

## Coût et pièges
Node 20 minimum.
Issues et PR réservées aux collaborateurs ; les PR générées par IA sans relecture sont fermées.

## Ce que ce n'est pas
Pas le serveur de mesure.
Pas un outil ouvert aux contributions spontanées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un frontal de site précis ; l'intérêt data est dans les mesures, pas ici.

