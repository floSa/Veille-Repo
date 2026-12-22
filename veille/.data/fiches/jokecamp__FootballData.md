---
schema: 1
depot: jokecamp/FootballData
source_readme_sha: d7ee69124da9f129
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# jokecamp/FootballData

> **Recueil de données** de football en CSV et JSON, pour analystes et curieux.

## Le problème
Les résultats et effectifs sont dispersés sur de nombreux sites et formats. Rassembler un jeu d'entraînement demande du nettoyage.

## Ce que ça fait vraiment
Chaque dossier contient un jeu par championnat ou compétition : Premier League 1992 à 2015, Bundesliga, MLS, Coupes du monde, championnats d'Europe, fichiers football-data.co.uk avec cotes, stades géolocalisés. Quelques scripts de conversion accompagnent le tout.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> EPL["EPL 1992 - 2015"]
  RD --> FD["football-data.co.uk"]
  RD --> WC["World Cups"]
  RD --> MLS["MLS"]
  PR["Parsers"] --> EPL
  FD --> ALL["Football-results 22 countries"]
```

## Essayer
Aucune commande documentée : cloner ou télécharger les fichiers.

## Coût et pièges
Gratuit. Les sources ont leurs propres conditions (certaines données sous Creative Commons) et le README prévient que fichiers et schémas bougent : forker pour figer.

## Ce que ce n'est pas
Ce n'est pas un flux à jour ni une API : les données sont anciennes, la couverture inégale (Coupes du monde très partielles) et l'ESPN API citée est retirée.

## Alternatives
Aucune hébergée par le dépôt ne le remplace ; le README renvoie à openfootball et à football-data.co.uk.

## Pour toi
À ignorer pour un projet sérieux : données figées et hétérogènes ; acceptable seulement pour un exercice pédagogique de nettoyage.

