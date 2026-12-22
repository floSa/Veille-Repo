---
schema: 1
depot: x2rr/funds
source_readme_sha: d26424775fbee338
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# x2rr/funds

> Extension Chrome et Edge qui suit l'estimation en temps réel de fonds chinois.

## Le problème
Suivre ses fonds pendant les heures de bourse oblige à ouvrir des sites.
Calculer gains et pertes à la main prend du temps.

## Ce que ça fait vraiment
Elle affiche variations et gains en badge et dans une petite fenêtre.
On saisit codes de fonds, parts et coût pour calculer le rendement estimé.
Elle montre graphiques, positions en actions, gérants et indices de marché.
La liste se synchronise par compte et s'exporte.

## Comment c'est branché
```mermaid
flowchart TD
  man["manifest.json"] --> bg["background.js"]
  man --> pop["popup/App.vue"]
  man --> opt["options/App.vue"]
  pop --> det["fundDetail.vue"]
  det --> ch["charts.vue"]
  bg --> hol["holiday.json"]
```

## Essayer
```bash
npm i
npm run watch:dev
npm run build
npm run build-zip
```

## Coût et pièges
Gratuit ; l'installation conseillée passe par le Chrome Web Store, le CRX manuel ne se met pas à jour.
La synchronisation passe par un service de compte hébergé.

## Ce que ce n'est pas
Pas un outil de trading ni un conseil financier.
Interface en chinois, centrée sur le marché chinois ; la version Firefox a été retirée.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : suivi personnel de fonds chinois, sans intérêt pour un travail data ou IA.

